# A036 组 · Voice Guard 语音隐私保护

[在线体验](https://121.36.97.231/#/methods/group_a036_voice_guard) · [算法源码与安装](https://github.com/Abyss-sword/Voice-Guard/tree/856d32bc606f9fa269c70d1b5e46c727b4f60b22) · [推理权重（120 MB）](https://121.36.97.231/downloads/VoiceGuard-A036.zip) · [报告、PPT 和逐组评分](https://github.com/Abyss-sword/Voice-Guard/tree/codex/huawei-ecs-reproduction/deliverables)

石锐杰（2665，组长，[miruikediyikeai](https://github.com/miruikediyikeai)）负责部署、前端接入和实验验证。张书瑞（1984，[Abyss-sword](https://github.com/Abyss-sword)）负责论文分析和实验设计。两人共同实现算法。

## 试听

打开在线页面，点击「用样例试一试」，选「原始 VG」并勾选「快速模式」，点击「开始处理」。返回原音、保护音、扰动、两份转换音和 JSON 报告。上传一段 0.25–8 秒的单人语音即可，每段最多 30 MiB；可选第二段音频作参考。

[原音](public/samples/group_a036_voice_guard/input.wav) · [保护后](public/samples/group_a036_voice_guard/output_defended.wav) · [用保护音合成的新句子](public/samples/group_a036_voice_guard/output_converted.wav) · [来源与参数](public/samples/group_a036_voice_guard/sample-provenance.json)

样例使用 VCTK 的 p225_040 和 p226_002，谱投影、完整步数、强度 0.05。保护音仍识别为 p225，合成音识别为 p246。页面只在 20 位注册说话人中匹配，自动选取参考时结果可能不同。

2026 年 12 月 12 日实测，Edge 上传后可播放 5 段音频，公网接口与本机 CPU 均返回 6 份文件。[浏览器记录](https://github.com/Abyss-sword/Voice-Guard/blob/856d32bc606f9fa269c70d1b5e46c727b4f60b22/docs/evidence/2026-12-12-expanded/browser-verification.json) · [接口说明](https://github.com/Abyss-sword/Voice-Guard/blob/856d32bc606f9fa269c70d1b5e46c727b4f60b22/platform/README-group.md)

## 本地运行

使用 Node.js 22，在已安装 Git 的终端执行：

```bash
git clone -b group_a036_submission --single-branch https://github.com/Abyss-sword/algorithm_research_frontend.git
cd algorithm_research_frontend
npm install
npm test
npm run build
npm run dev
```

打开终端显示的地址，选择 Voice Guard。默认使用华为云 T4 服务，实例需开机。本地推理按[算法仓库的 CPU 或 CUDA 步骤](https://github.com/Abyss-sword/Voice-Guard/tree/codex/huawei-ecs-reproduction)启动 `python scripts/demo.py`，再将[方法配置](public/methods/group_a036_voice_guard.json)的 `adapter.endpoint` 改为 `http://127.0.0.1:8020/process`，刷新页面。

| 参数 | 用途 |
|---|---|
| `eps` | 扰动强度，默认 0.05，范围 0.02–0.30 |
| `fast_mode` | 快速模式 300/200 步，关闭后 3000/1500 步 |
| `method` | `vg` 原法或 `vg-projected` 谱投影 |
| `target_speaker` | 指定注册编号，留空自动匹配 |
| `preserve_context` | 保留裁剪区间外的声音，默认关闭 |

## 复现与改进

基于 [IJCAI 2023 论文](https://www.ijcai.org/proceedings/2023/535)、[作者代码](https://github.com/WHUB401/Voice-Guard) 和 [AdaIN-VC](https://github.com/jjery2243542/adaptive_voice_conversion)，实现两阶段波形优化、听觉掩蔽、谱投影和上下文保留。[适配器](algorithms/group_a036_voice_guard/adapter.py)负责上传和返回结果。

在 200 条新录音上，离线快速方案保留了 197 条原音的声纹。800 组转换中，未保护时三项合格的有 213 组，保护后其中 132 组模仿失败。[实验设计与分析](https://github.com/Abyss-sword/Voice-Guard/blob/codex/huawei-ecs-reproduction/docs/35_扩样验证.md)
