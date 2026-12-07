## MuMuNetSim {TAG}

MuMu 模拟器单实例 / 局域网手机的**弱网、断网、延迟**模拟工具。下载即用，零安装。

### 下载哪个
- **MuMuNetSim-{TAG}-single.zip**（推荐）：解压得到**一个 exe**，首次运行自动解包内置的
  adb（platform-tools）与 clumsy/WinDivert，拷到共享盘 / IM 发同事都行。
- **MuMuNetSim-{TAG}.zip**：目录版（exe + `adb\` + `clumsy\` + 使用说明 + 第三方许可）。

### 固定下载链接（永远指向最新版，适合发群里）
- 单文件版：https://github.com/Sueroyal/MuMuNetSim-/releases/latest/download/MuMuNetSim-single.zip
- 目录版　：https://github.com/Sueroyal/MuMuNetSim-/releases/latest/download/MuMuNetSim.zip

### 能做什么
| 目标 | 能力 |
|---|---|
| MuMu 实例（每个实例独立） | 断网 / 丢包 15%~100% / **延迟 ms + 抖动 ms + 限速 KB/s**（上行、下行可分别设） |
| 局域网手机（adb 无线调试） | 断网 / 丢包（需 root）/ **时延/抖动/限速（免 root，走本机内置延迟代理）** |
| 全局 | clumsy 整机弱网（延迟+丢包） |

### 套用即生效 + 生效耗时量化（v1.6/v1.7）
- 「改完立刻套用」：单元格一改就直接走套用队列，不再等轮询周期（原来最多等 2s）；
- 「端口 300ms 跟踪」：延迟引擎自带端口跟踪线程，游戏新开的连接 300ms 内并入过滤器
  （原来是 4s 一轮，且新连接可能一直漏过去）；
- 「圆形生效指示灯」：每行尾部一个圆点 —— 灰=未干预，黄=已下发待确认（还没抓到流量 / 刚套用），
  绿=已确认生效（设备内 iptables 回读确认、或延迟引擎已在收发该实例的包），红=失败/未生效；
  鼠标悬停有具体原因与收发计数。
- 「生效耗时量化」：实际状态列与指示灯悬停里会给出
  **下发 Xms**（改完 → 指令/规则落地，含规则回读确认）与 **接管 X.Xs**（延迟引擎起 → 抓到该实例第一个包，
  也就是"游戏多久才真正吃到延迟"）。日志同样记录，方便你量化验收。
  参考值：丢包/断网类下发约 0.9s（3 次 adb 往返），延迟引擎接管取决于游戏下次发包（通常 <2s）。
- 「PID 列」：表格新增 `PID(VMM/窗口)`，VMM=MuMuVMMHeadless（资源监视器「网络」里看到的就是它，
  延迟引擎按它的端口过滤）、窗口=MuMuNxDevice；实例重启后 PID 会自动刷新。

- 断网/丢包在设备内部下发 iptables，只影响目标实例/手机，秒级生效，重启即还原；
- 延迟/抖动/限速用宿主侧 WinDivert 抓包引擎，按实例的 MuMuVMMHeadless 端口隔离，多实例可同时用不同参数；
- 「刷新实例」= 一键环境自检（MuMu 路径来源、adb 版本、WinDivert 服务、权限、实例与端口）。

### 使用前提
- Windows 10/11 x64（.NET Framework 4.x 系统自带）
- 首次运行点 UAC「是」（延迟引擎需要 WinDivert 驱动）
- MuMu 装在哪都行（自动探测；找不到会让你手动指定）
- 未签名，SmartScreen 拦一下时点「更多信息 → 仍要运行」

### 校验
{HASHES}

日志：`%TEMP%\MuMuNetSim.log`　命令行自检：`MuMuNetSim.exe /selfcheck`
