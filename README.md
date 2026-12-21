# A036 · Voice Guard 语音隐私主动防御

**两种验收方式**　[本机 CPU](#本机运行) · [自己的云服务器（GPU 或 CPU）](docs/A036-cloud.md)。均不需要本组的华为云账号。首次联网安装依赖、下载网盘权重和算法源码，之后即可在所选机器上推理。

[百度网盘权重](https://pan.baidu.com/s/1LGt1YAlMahOmymow0jpfCw?pwd=9ibs)（提取码 `9ibs`） · [课程 PR #7](https://github.com/lym-lab/algorithm_research_frontend/pull/7) · [实验报告](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/deliverables/石锐杰2665_张书瑞1984_Voice%20Guard.pdf) · [答辩 PPT](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/deliverables/A036-Voice-Guard-WPS.pptx)

## 用自己的云服务器复现

**[云端复现指南（从选机器到真实音频验收）](docs/A036-cloud.md)**。本组用华为云 Ubuntu 22.04、Python 3.10.12、Tesla T4 和 PyTorch 2.5.1+cu124。其他 Linux x86-64 机器可按驱动选 `cu118`、`cu121`、`cu124`，没有显卡可用 `cpu`。不需要本组账号、私钥或云端地址。

推荐将推理服务放在自己的服务器上，助教电脑运行网页。指南从 SSH 登录、传输权重开始，给出 [cloud.sh](algorithms/group_a036_voice_guard/cloud.sh) 的安装、运行、检查命令，以及如何映射端口、配置同域 HTTPS 和排错。服务器端 `A036_PORT` 控制监听端口，网页端 `VITE_A036_ENDPOINT` 指定实际接口。用浏览器时先核对工作台显示的接口地址。

[Ubuntu 推理检查记录](algorithms/group_a036_voice_guard/ubuntu-check.json) · [本组 T4 原始环境记录](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/docs/evidence/2026-11-09-discriminant/runtime-environment.json)

## 本机运行

准备 Git、64 位 Python 3.12、Node.js 22 或 26（含 npm）。克隆后在仓库根目录执行后续命令。Windows 建议用较短的目录，例如 `D:\course`，避免 Python 依赖路径过长。

### 第一步 · 获取代码和权重

```sh
git clone --depth 1 --branch group_a036_submission https://github.com/Abyss-sword/algorithm_research_frontend.git
cd algorithm_research_frontend
```

从上方百度网盘下载 **`VoiceGuard-A036.zip`**（约 120 MB），直接放在 `package.json` 旁边，保留 ZIP，不用手动解压。若已经克隆过，请先确认 `git branch --show-current` 输出 `group_a036_submission`，并更新到最新提交。

```text
algorithm_research_frontend/
├── package.json
├── VoiceGuard-A036.zip                 ← 放在这里
├── algorithms/group_a036_voice_guard/
│   ├── local.py
│   └── requirements.txt
└── public/samples/group_a036_voice_guard/
```

### 第二步 · 终端 A 启动推理服务

**Windows PowerShell**。若 `py` 不可用，先用 `python --version` 确认是 3.12，再把第一行的 `py -3.12` 换成 `python`。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r algorithms/group_a036_voice_guard/requirements.txt
.\.venv\Scripts\python.exe algorithms/group_a036_voice_guard/local.py
```

**Linux x86-64**。先装 CPU 版 PyTorch，避免安装 CUDA 运行库。

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install torch==2.5.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -r algorithms/group_a036_voice_guard/requirements.txt
.venv/bin/python algorithms/group_a036_voice_guard/local.py
```

[启动脚本](algorithms/group_a036_voice_guard/local.py) 会校验压缩包，首次从 GitHub 获取[固定版本 00e852f](https://github.com/Abyss-sword/Voice-Guard/tree/00e852f74177bc1630d0c1c3b51f25c22269f782)，在 `.local-a036/Voice-Guard/` 恢复模型、声纹库和参考音频。无需手动克隆第二个仓库。看到 `Uvicorn running on http://127.0.0.1:8020` 后，打开 [本机健康检查](http://127.0.0.1:8020/health)，确认 `status` 是 `ok`。**保留这个终端。**

### 第三步 · 终端 B 启动网页

另开终端，进入同一个 `algorithm_research_frontend` 目录。Windows PowerShell 用下面两行，Linux 将 `npm.cmd` 换成 `npm`。

```powershell
npm.cmd ci --no-audit --no-fund
npm.cmd run dev -- --port 5173 --strictPort
```

打开 **[本机 Voice Guard 工作台](http://127.0.0.1:5173/#/methods/group_a036_voice_guard)**。看到“推理接口 · 127.0.0.1:8020”即可。未设置 `VITE_A036_ENDPOINT` 且用 `127.0.0.1` 或 `localhost` 访问时，[前端](src/lib/catalog.js) 自动把 A036 的上传、进度和结果下载指向本机，无需改 JSON。本机接口不可用时会报错，不会转发给云端。

### 第四步 · 用短录音跑通一次

1. 在样例区选择 **「谱投影 · p225」**，然后点 **「用样例试一试」**。只点试听按钮不会运行算法。
2. 确认已载入 `input.wav`，说话人 `p225`，方法「快速谱投影」，`ε = 0.05`，开启快速模式和保留完整音频。第二段参考录音留空。
3. 点「开始处理」。本组 Windows 笔记本首次 CPU 实测约 **9 分 27 秒**，具体耗时取决于机器。页面会显示音色优化、谱投影、合成对照音频和声纹对比。服务一次只处理一个任务，请勿反复提交。
4. 结果区应返回 **5 个 WAV 和 1 份 `report.json`**。报告中 `method` 为 `vg-fast`，`iters1` 为 300，`iters2` 为 200。先听原音与保护音，再对比两段模仿音。本次 p225 实测出现“原音合成时已不匹配该声纹”，表示这次对照本来就未能模仿本人。可据此检查流程，但不能计为防护成功。

要体验完整改进，选择「本人录音 · p245」，重新点「用样例试一试」，保留「自适应谱投影 + 合成反馈」。这会额外试合成，CPU 耗时更长。若复核未通过，页面显示实际保留的上一版。自己上传录音请留空说话人编号。

结果保存在 `.local-a036/Voice-Guard/outputs/platform_jobs/<任务编号>/`。取消只结束浏览器等待。处理结束后临时上传文件会删除，结果目录含原音，可在下载后删除对应任务目录。结束运行在两个终端各按 `Ctrl+C`。下次只需执行终端 A 和 B 各自的最后一条命令，并保留原 ZIP。

## 常见问题

| 现象 | 处理办法 |
| --- | --- |
| 找不到压缩包或校验失败 | 检查文件名和位置，也可在启动命令末尾加 `--bundle "D:\模型\VoiceGuard-A036.zip"`。校验失败请重新下载原包。 |
| 首次获取后端源码失败 | 恢复 GitHub 连接后重新执行启动命令。若已有指定提交的算法 Git 仓库，可追加 `--source "D:\course\Voice-Guard"`，结果会保存在该仓库下。 |
| `No matching distribution` 或 `ModuleNotFoundError` | 使用 64 位 Python 3.12 创建独立环境，安装与启动都使用同一个 `.venv` 下的 Python。请勿直接运行适配器文件。 |
| 页面能试听却无法计算 | 先查 `http://127.0.0.1:8020/health`，再确认浏览器地址是 `127.0.0.1:5173`。若 5173 被占用，可换成 5174 并相应修改网页地址。 |
| 想复核 82.6% | 见下方实验复核。单条录音的网页相似度无法直接换算为整批防护率。 |

<details><summary>权重校验和环境信息</summary>

`VoiceGuard-A036.zip` 共 120,375,345 字节，SHA-256 为 `b3ba15f216ee5cfe07811e984ba1281db923c643c13194a93a307eade451e47a`。启动时自动核对。包内含 AdaIN-VC、ECAPA、两个注册库及 20 条参考录音。另 5 条反馈用语音和目标特征随固定版本算法源码提供。

本次实测使用 Windows 11 x64、Intel i5-1240P、约 24 GB 内存、Python 3.12.14、PyTorch 2.5.1 CPU、Node.js 26.14.0、npm 11.21.3。依赖见 [Python 清单](algorithms/group_a036_voice_guard/requirements.txt) 与 [npm 锁文件](package-lock.json)。

</details>

## 小组与项目

我们在用户发布的单人录音中加入小幅扰动，目标是保留说话内容和本人的音色，同时让语音转换模型更难模仿本人。

| 信息 | A036 组 |
| --- | --- |
| 选题 | Voice Guard 语音隐私主动防御 |
| 石锐杰（2665，组长） | [miruikediyikeai](https://github.com/miruikediyikeai)，算法复现、华为云部署、实验设计与验证 |
| 张书瑞（1984） | [Abyss-sword](https://github.com/Abyss-sword)，论文分析、算法复现和前端接入 |
| 方法 ID | `group_a036_voice_guard`，见[配置](public/methods/group_a036_voice_guard.json)和[索引](public/methods/index.json) |
| 提交分支 | [Abyss-sword/algorithm_research_frontend · group_a036_submission](https://github.com/Abyss-sword/algorithm_research_frontend/tree/group_a036_submission) · [课程 PR #7](https://github.com/lym-lab/algorithm_research_frontend/pull/7) |

## 论文与代码来源

- Jingyang Li 等，IJCAI 2023：[Voice Guard: Protecting Voice Privacy with Strong and Imperceptible Adversarial Perturbation in the Time Domain](https://www.ijcai.org/proceedings/2023/535)。
- 方法参考：[作者代码 bd7bc56](https://github.com/WHUB401/Voice-Guard/tree/bd7bc56ab8c2b9607e7e6e873e24c0b5b9ce9c86)、[AdaIN-VC d1cad9f](https://github.com/jjery2243542/adaptive_voice_conversion/tree/d1cad9fb4eff74ca56714f9a2527124132fb1ed7)（[Apache 2.0](https://github.com/jjery2243542/adaptive_voice_conversion/blob/d1cad9fb4eff74ca56714f9a2527124132fb1ed7/LICENSE)）。
- [本组算法源码 00e852f](https://github.com/Abyss-sword/Voice-Guard/tree/00e852f74177bc1630d0c1c3b51f25c22269f782)。样例来自 [CSTR VCTK](https://doi.org/10.7488/ds/2645)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)），经重采样、裁剪、保护和转换，见[来源与文件校验值](public/samples/group_a036_voice_guard/sample-provenance.json)。

## 本组实现内容

| 功能 | 状态 | 实现与验证 |
| --- | --- | --- |
| 论文复现 | 已完成 | [两阶段优化](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/vguard/attack.py)：先改变模型提取的音色，再用听觉掩蔽控制噪声，选择 `vg` 试听。 |
| 音质改进 | 已完成 | [处理流程](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/vguard/pipeline.py)：谱投影压低超出掩蔽阈值的噪声；保留首尾可减少轻声词被裁掉的情况。 |
| 合成反馈与自适应预算 | 已接入 | [反馈优化](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/scripts/trial_alternatives.py)：用试合成结果决定是否替换基线录音。网页显示反馈和自适应候选是否被采用。 |
| 平台接入 | 已完成 | [工作台](src/components/Workbench.jsx)载入样例，[适配器](algorithms/group_a036_voice_guard/adapter.py)处理音频，返回 5 个 WAV 和 1 份 JSON。 |

## 输入、输出与参数

每个字段上传一段 WAV、MP3、FLAC 或 Ogg/Vorbis，限 0.25–8 秒、30 MiB 以内、8–96 kHz，单声道或双声道。

| 输入字段 | 必填 | 用途 |
| --- | --- | --- |
| `defend_audio` | 是 | 要保护的单人录音，提供说话人的音色。 |
| `adv_audio` | 否 | 另一位说话人的录音，提供扰动方向和合成内容。留空时从注册库选取。 |

| 参数 | 类型 | 默认值与范围 | 作用 |
| --- | --- | --- | --- |
| `method` | select | `vg`、`vg-fast`、`vg-feedback`、`vg-adaptive`，网页默认最后一项 | 原始 VG、快速谱投影、合成反馈或自适应预算 |
| `eps` | number | 0.05，0.02–0.30，步长 0.01 | 控制扰动强度 |
| `fast_mode` | boolean | `true` | 开启时第一阶段 300 步，第二阶段每轮最多 200 步。关闭后分别为 3000、1500 步 |
| `target_speaker` | text | 留空，最多 16 字符 | 留空使用本次上传原音作参考。已注册样例可填 `p245` |
| `preserve_context` | boolean | 网页默认 `true` | 开启时接回裁剪区以外的原声 |

| 输出 | 内容 |
| --- | --- |
| `original_trimmed.wav`、`defended.wav`、`delta.wav` | 处理所用原音、保护音和两者的差值 |
| `conv_from_clean.wav`、`conv_from_defended.wav` | 分别参考原音和保护音合成的同一句话 |
| `report.json` | 参数、阶段耗时、ECAPA 相似度、候选筛选结果和扰动预算 |

## 样例与实验复核

| 样例 | 输入 | 实际输出 | 参数与观察重点 |
| --- | --- | --- | --- |
| p225_040 | [原音](public/samples/group_a036_voice_guard/input.wav) | [保护音](public/samples/group_a036_voice_guard/output_defended.wav) · [合成音](public/samples/group_a036_voice_guard/output_converted.wav) | `vg-projected`、`eps=0.05`、`target_speaker=p225`，关闭快速模式和首尾保留。保护音匹配 p225，合成音匹配 p246。 |
| p245_098 | [原音](public/samples/group_a036_voice_guard/p245-input.wav) | [自适应保护音](public/samples/group_a036_voice_guard/p245-defended.wav) | 离线实验，保护前后均匹配 p245。 |
| p245_098 × p227_002 | [原音合成](public/samples/group_a036_voice_guard/p245-clean-vc.wav) | [保护音合成](public/samples/group_a036_voice_guard/p245-protected-vc.wav) | 同句转写均正确，GE2E 从 p245 变为 p246。 |

以上为预先生成的试听样例。p225 的 `vg-projected` 是早期额外细化 1,000 步的配置，首次本地运行使用 `vg-fast`，结果可以不同。p225 试听样例用 p226_002 作转换内容。页面第二段留空时由服务选取，合成的句子可能不同。

[试听 p228 三段合成音](https://github.com/Abyss-sword/Voice-Guard/blob/codex/huawei-ecs-reproduction/deliverables/audio/p228-三段合成音.wav)，依次为未保护、快速谱投影和加入合成反馈。三段转写都正确，声纹依次匹配 p228、p228、p230。

固定参数后，从同一批 20 位说话人中各另抽 2 条录音。160 组未保护转换中，46 组同时通过声纹、音质和转写检查。VG 快速复现、快速谱投影、加入合成反馈、再调扰动预算分别防住 4、30、35、38 组（最终 82.6%）。自适应调整比固定预算多防住 3 组，36/40 条发布音合格。此前 200 条回测为 184/213（86.4%），含 40 条开发录音。

**复核本组报告的四组对照。** 首次取得后端源码后，在前端仓库根目录执行以下命令。Windows 可将 `python` 换成 `py -3.12`，Linux 可换成 `python3.12`。脚本只依赖 Python 标准库。

```sh
cd .local-a036/Voice-Guard
python tools/paired_report.py
```

四种方案的 `eligible` 都应为 46，`success` 依次为 4、30、35、38。脚本从已保存的逐组分数重新统计。网页实际运行单条推理，使用 ECAPA 比较声纹。重新生成整批实验还需要完整语料和独立评价模型，详见[四组实验说明](https://github.com/Abyss-sword/Voice-Guard/blob/00e852f74177bc1630d0c1c3b51f25c22269f782/docs/39_新录音四组对照.md)。

## 验证与附加文档

[本地 CPU 验证记录](algorithms/group_a036_voice_guard/local-check.json)包括 p225 真实推理各阶段、下载文件大小和声纹相似度。测试时浏览器只允许访问本机，Python 依赖由本机缓存的安装包安装。另在 Ubuntu 22.04（WSL）完成了 CPU 实测，见[云端指南](docs/A036-cloud.md)。

- 前端根目录运行 `npm test` 和 `npm run build`，检查接口路由、文件处理与生产构建。
- [GitHub Pages 在线试听](https://miruikediyikeai.github.io/voice-guard-a036/)提供预录样例。该站点的实时计算需要云主机在线，本地验收请用本文的本机工作台。
- [实验分析与逐组评分](https://github.com/Abyss-sword/Voice-Guard/blob/codex/huawei-ecs-reproduction/docs/39_新录音四组对照.md) · [报告源码、讲稿与复核材料](https://github.com/Abyss-sword/Voice-Guard/tree/codex/huawei-ecs-reproduction/deliverables) · [浏览器验证记录](https://github.com/Abyss-sword/Voice-Guard/blob/codex/huawei-ecs-reproduction/docs/evidence/2026-12-12-expanded/browser-verification.json)
- [模型来源与校验值](https://github.com/Abyss-sword/Voice-Guard/blob/codex/huawei-ecs-reproduction/docs/32_资源索引与恢复.md) · [接口说明](https://github.com/Abyss-sword/Voice-Guard/blob/codex/huawei-ecs-reproduction/platform/README-group.md) · [云端部署](docs/A036-cloud.md)
- [平台使用说明](docs/使用说明.md) · [算法接入规范](docs/算法接入规范.md) · [接入自查](docs/接入自查清单.md) · [提交指南](docs/算法提交指南.md) · [小组 README 模板](docs/小组README模板.md) · [贡献说明](CONTRIBUTING.md)
