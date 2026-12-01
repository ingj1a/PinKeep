# 公开验证摘要

版本：2.0.0.32 / Stage IV.4。证据日期：2026-11-30 至 2026-12-01。

| 检查 | 结果与范围 |
|---|---|
| Node.js 回归 | PASS：开发版与生产目录分别通过既有 40 套测试；包含模拟 Chrome API 和 I/O |
| 第一方 JS 语法 | PASS：生产 49/49 |
| 生产包完整性 | PASS：新增许可附件后的 104 个条目逐项校验；Manifest、权限、版本与第三方运行文件保持一致 |
| Windows 真实 Chrome | PASS（受控范围）：Chrome 143，独立配置、本机 HTTP 页面和自有合成素材；覆盖后台、页面扫描、弹窗、Offscreen、两个 Worker、下载与支持的队列操作 |
| 原生侧栏 | PASS：可见 Chrome 的真实 SIDE_PANEL 上下文、资源卡片和侧栏内容截图已核对 |
| 真实外站下载 | PASS（有限范围）：MDN 标准视频示例页 MP4 保存完成，字节哈希与源文件一致 |
| 已知外站限制 | GitHub 仓库图片的不可读跳转被安全检查拒绝；原始图片文档未运行采集脚本；MDN 交互式编辑器页面未发现视频。未绕过安全检查 |
| 设备矩阵与大文件压力 | NOT_RUN：其他系统/Chrome 版本矩阵及近 8 GiB 压力仍未执行 |
| Private GitHub Actions | PASS：生产构建、回归、SABR 重建、打包与真实 Chrome 自动化已执行 |
| 第三方发行许可 | BLOCKED：FFmpeg 精确对应源码证明和集成授权边界待确认；SABR 构建来源已核验 |

49 个第一方脚本由 610,965 字节降至 440,460 字节。三次受控样本中，生产版启动及下载测量耗时增加，转换耗时接近；当前证据不支持性能提升结论。测试包含自动化轮询成本，不能外推真实网站速度或全部设备资源占用。

本仓库不包含完整研发工程、内部测试或私人诊断。工程测试不代表第三方认证，也不代表所有网站成功率。[Public Beta 1](https://github.com/ingj1a/PinKeep/releases/tag/v2.0.0.32-beta.1) 已开放，欢迎用户提供可复现的环境与结果反馈。发布不改变上述未验证项及第三方核查状态。

外站示例：[MDN 标准视频页面](https://mdn.github.io/learning-area/html/multimedia-and-embedding/video-and-audio-content/multiple-video-formats.html)。单个示例通过不代表 Pinterest、YouTube、Bilibili 等平台已全部验收。
