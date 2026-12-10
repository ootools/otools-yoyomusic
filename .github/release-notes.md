# 悠悠乐听 · OTools 独立插件 0.1.8

本次更新：

- 曲库记录可删除：任意列表右键曲目选择「从曲库移除记录」，二次确认后同时清理曲库、所有歌单、播放历史与恢复点；不会删除磁盘上的音乐文件。
- 文件被删除/移动后不再卡住播放：读文件失败会把曲目标记为「文件缺失」，自动跳到下一首可播曲目；全部缺失则停止并提示，不会空转。
- 曲库出现缺失曲目时显示批量移除入口，可一次清理所有缺失记录；重新导入同一路径会重扫并恢复正常状态。
- 移除正在播放的曲目时立即停媒体并释放资源，迟到的媒体事件不会误切歌。

## 下载

| 系统 | 架构 | .oplg后缀 | 包内库 |
|---|---|---|---|
| Windows | x64 | windows | lib/Windows.dll |
| Windows | ARM64 | windows-arm | lib/Windows.dll |
| macOS | Apple Silicon | macos | lib/macOS.dylib |
| macOS | Intel | macos-intel | lib/macOS.dylib |
| Linux | x64 | linux | lib/Linux.so |
| Linux | ARM64 | linux-arm | lib/Linux.so |

每个包均包含真实对应架构lib。Windows静态CRT，macOS ad-hoc签名。原生lib提供健康查询、本地LRC解析和安全关闭回执；音频仍通过Web Audio播放。

本地432条前端测试、21条原生FFI/JSON测试和发布脚本测试、严格类型检查及构建验证通过。六平台产物由CI编译并核验OS/CPU、ABI、CRC和SHA256。跨系统真实OTools透明置顶、拖动和后台播放仍须实机验证，不因CI构建而宣称已完成。

完整对应源码和AGPL-3.0-or-later许可证随 `.oplg` 的 `source/` 提供；PAT/本地配置不进入源码、包或发布日志。
