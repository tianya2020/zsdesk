# 自动出包说明（GitHub Actions）

本文说明如何把 `main` 分支编译成可下载的可执行文件与 Windows 安装程序，以及这套云端出包链路的组成和已知注意事项。面向需要重新出包或排查构建失败的接手人。

## 产物一览

| 产物 | Release 标签 | 文件 | 用途 |
|---|---|---|---|
| 绿色单文件 EXE | `exe-latest` | `ZSDesk-full-x64.exe` | 双击即运行，免安装、无卸载入口；全量版 |
| 安装程序 | `installer-latest` | `ZSDesk-{版本}-full-x64-setup.exe` | Inno Setup 安装向导，注册开始菜单快捷方式与卸载入口；全量版 |
| 免安装压缩包 | `installer-latest` | `ZSDesk-{版本}-full-x64.zip` | 随安装包一同产出的便携目录 |

两个标签都固定在同一个 Release 上，每次重新出包只是更新资产，因此下载链接永远不变：

- EXE：`https://github.com/<账号>/zsdesk/releases/download/exe-latest/ZSDesk-full-x64.exe`
- 安装包：`https://github.com/<账号>/zsdesk/releases/download/installer-latest/ZSDesk-{版本}-full-x64-setup.exe`

当前仓库账号为 `tianya2020`（fork 自 `qiu7824/zsdesk`），上游关系保留在 `origin`。

## 如何重新出包

两种情况都会触发全部三个 workflow（`build.yml` 是原仓库的测试与全版本检查，`build-exe.yml` 和 `build-installer.yml` 是新增的出包流程）：

1. 向 `main` 推送提交；
2. 在 GitHub 仓库的 Actions 页面手动运行 `Build EXE` / `Build installer`（两者都带 `workflow_dispatch`）。

只需产物时，直接手动触发对应的出包 workflow 即可，不必等 `build.yml`。出包完成后到对应 Release 页面确认资产时间与大小是否更新。

`build-exe.yml` 与 `build-installer.yml` 都声明了 `contents: write` 权限，用于向 Release 上传资产；若新 fork 的 Actions 默认权限为只读，需在仓库 Settings → Actions → General 中把 Workflow permissions 设为 Read and write。

## 出包链路

两个出包 workflow 共用同样的前置结构：

1. 检出 `zsdesk`，再从 `packaging/zsui-revision.txt` 读取固定 revision 检出同级目录 `zsui`（`scripts/package.ps1` 按 `..\zsui` 定位该依赖）；
2. 安装 Rust stable 1.99.0（MSVC 工具链，windows-latest 自带）；
3. 编译 -p zsdesk-app release。

差别在后半段：

- `build-exe.yml`：直接把 `target/release/zsdesk-app.exe` 复制为 `ZSDesk-full-x64.exe`，用 `softprops/action-gh-release@v2` 发布到 `exe-latest`。全量版即默认 features（`network` + `desktop`），`edition.rs` 将其识别为 `full`。
- `build-installer.yml`：调用项目自带的 `scripts/package.ps1 -Editions full -InnoCompiler <ISCC路径>`。该脚本会编译 Listary 插件、组装带 `manifest.json` 和逐文件 SHA256 校验的 payload、打 ZIP，再用 Inno Setup 6 生成 setup.exe，最后把 ZIP 与 setup.exe 发布到 `installer-latest`。脚本在校验通过前不会把产物移入正式输出目录，因此失败时不会留下半套包。

`build.yml` 上游已存在，负责 workspace 测试与各 edition 的 `cargo check`，不产出 Release 资产。

## 为什么放在云端而不是本机

本机出包存在两个硬障碍：

- `scripts/package.ps1` 的 `Get-BuildInfo` 会**实际运行**编译出的 exe（`--build-info`）来核对版本与 edition；本机 GNU 工具链编译的程序在该 Windows 10 LTSC 1809 上报 `0xc0000139`（`STATUS_ENTRYPOINT_NOT_FOUND`），无法完成校验。MSVC 工具链在本机因 Visual Studio Build Tools 安装失败（`exit 5002`）也不可用。
- 本机未安装 Inno Setup 6。

云端 `windows-latest` 具备 MSVC、.NET Framework 与 Inno Setup，整条链路可跑通。这也是新增 workflow 而不是在本机搭环境的原因。

## 已知构建陷阱与处理

这些是新增 `build-installer.yml` 时实际踩过的坑，均已写入 workflow；改动打包脚本时不要回退。

1. **Listary 锁定还原失败（`NU1004`）**：仓库里的 `native/listary/packages.lock.json` 由非 Windows SDK 生成，把 `Microsoft.NETFramework.ReferenceAssemblies` 列为直接依赖，而 Windows runner 的 SDK 不注入它，导致 `package.ps1` 中的 `-p:RestoreLockedMode=true` 报 lock 与项目不一致。处理：在调用 `package.ps1` 之前先执行
   `dotnet restore native/listary/Listary.FileAppPlugin.ZSDesk.csproj --force-evaluate -p:ZSDeskBuildRoot=<临时目录>`
   让本机 SDK 重写 lock 文件。

2. **缺少简体中文语言文件**：Inno Setup 6 默认不安装 `ChineseSimplified.isl`，`zsdesk.iss` 加载它会报 `Couldn't open include file`；官方语言包下载地址 `https://jrsoftware.org/download.php/islang` 已失效（404）。处理：把官方仓库 `jrsoftware/issrc` 的 `Files/Languages/ChineseSimplified.isl`（Inno Setup 6.5.0+）随项目提交在 `packaging/windows/ChineseSimplified.isl`，workflow 在探测到 ISCC 后将其复制到编译器的 `Languages` 目录。不要改回运行时下载外部文件。

3. **CI 状态短暂空窗**：GitHub Actions API 在 run 切换阶段可能短暂返回空的 `status` / `conclusion`，轮询脚本应继续重试，不要据此判定失败。判断失败以 job 日志里的 error 行为准。

4. **本地下载大文件易中断**：GitHub Release 跳转域名在当前网络下会让 curl / Invoke-WebRequest 中途失败或静默退出。可靠做法是用 `curl -L -C -` 断点续传，下载后同时核对文件大小和 GitHub API 资产对象的 `digest` 字段（SHA256），不要只看文件大小。

## 验证清单

出包成功后建议逐项确认：

- Release 资产的大小与本地域名的 SHA256 均与 API `digest` 一致；
- 安装包可在目标 Windows 版本上运行安装向导，开始菜单出现 ZSDesk，系统「应用和功能」中可见卸载入口；
- 安装后菜单 `≡ → 标签页` 中可见【在新标签页中打开】，勾选后双击文件夹与单击收藏栏书签均新开标签，目标文件夹已打开时复用已有标签。
