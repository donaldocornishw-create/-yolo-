# 地瓜派 RDK X5 · YOLOv8n-seg 14 类道路场景实例分割

把自训练的 **yolov8n-seg（14 类：红绿灯 / 车辆 / 行人 / 斑马线 / 车道线 / 转向箭头 / 自行车）**
部署到 **地瓜派 RDK X5** 的 BPU 上，包含完整链路：

```
best.pt ──官方 monkey-patch──▶ best.onnx ──hb_mapper 量化编译──▶ best_bayese_640x640_nv12.bin ──▶ 板端 BPU 推理
```

![板子 HDMI 屏幕实时效果](docs/screenshots/board_screen.png)

## 特性

- **自包含**：板端脚本不依赖 `rdk_model_zoo` 仓库，clone 下来直接跑
- **三种看效果的方式**：命令行出图/出视频 · 网页 MJPEG 实时流 · HDMI 全屏窗口
- **双后端**：`--model xxx.bin`（BPU）与 `--onnx xxx.onnx`（CPU 兜底），一行切换
- **完整转换链路**：ONNX 导出脚本 + 量化编译脚本 + 踩坑记录，换模型 3 条命令搞定
- **中文注释**，参数和坑都写在文档里

## 实测性能（RDK X5 8G，RDK OS 3.5.0，2026-12-11）

| 项目 | CPU（onnxruntime 1.23） | BPU（.bin） |
| --- | --- | --- |
| 单帧推理 | 499 ms | **15~19 ms** |
| 整链路帧率（含前后处理/画图/编码） | 1.7 FPS | **8.0~8.5 FPS** |
| 模型体积 | 12.5 MB (.onnx) | **3.9 MB** (.bin) |
| 量化 cosine similarity | — | **0.995**（官方要求 ≥0.99） |
| 编译耗时 | — | 约 3.5 分钟（2 核 VM） |

> 整链路 125 ms 里 BPU 只占 16 ms，**瓶颈在 CPU 侧后处理**（掩码解码 + 画图 + 编码）。
> 想更快：只画框不画掩码 / 不编码直接显示 / 换 C++ 接口。

## 目录结构

```
.
├── rdk_run_seg.py            # 命令行推理：单图 / 视频
├── rdk_stream.py             # 网页实时推流（MJPEG + 统计页）
├── rdk_view.py               # HDMI 全屏实时查看
├── class_names.txt           # 14 类类别名（顺序必须与训练一致）
├── start_stream.sh           # 一键启动网页推流
├── start_view.sh             # 一键启动全屏查看
├── model/
│   ├── best_bayese_640x640_nv12.bin   # 编译好的 BPU 模型（可直接跑）
│   └── best.onnx                       # 导出好的 ONNX（重新编译用）
├── media/
│   └── demo_front_10s.mp4    # 10 秒测试视频
├── convert/                  # 模型转换链路
│   ├── export_monkey_patch.py  # ONNX 导出（来自 D-Robotics model zoo）
│   ├── mapper.py               # 量化编译（来自 D-Robotics model zoo）
│   ├── convert_on_linux.sh     # 一键编译
│   └── setup_conda_vm.sh       # 建 Python 3.10 环境 + 装工具链
├── tools/
│   ├── check_display.sh      # 检查板子显示环境（DISPLAY / HDMI / OpenCV GUI）
│   └── shot_screen.sh        # 抓板子屏幕截图（调试用）
└── docs/
    ├── 部署说明.md            # 完整部署文档（含踩坑清单）
    └── screenshots/
```

## 快速开始（板端）

```bash
git clone <你的仓库地址> && cd <仓库目录>

# 1) 单张图
python3 rdk_run_seg.py --model model/best_bayese_640x640_nv12.bin \
    --image media/test.jpg --out out.jpg

# 2) 整段视频
python3 rdk_run_seg.py --model model/best_bayese_640x640_nv12.bin \
    --video media/demo_front_10s.mp4 --out out.mp4

# 3) HDMI 屏幕全屏实时看（板子桌面终端里跑）
python3 rdk_view.py

# 4) 网页实时看：浏览器打开 http://<板子IP>:8080
bash start_stream.sh
```

依赖（RDK OS 3.5.0 一般已自带）：

```bash
pip install numpy opencv-python scipy
python3 -c "import hbm_runtime; print('hbm_runtime OK')"   # 板端 BPU 必需
```

## 参数速查

| 参数 | 说明 |
| --- | --- |
| `--model` | BPU 模型 `.bin` |
| `--onnx` | ONNX 模型（CPU 兜底，慢 20 倍） |
| `--image` / `--video` | 输入（二选一） |
| `--source`（view/stream） | 视频路径或摄像头编号 `0` |
| `--classes 14` | 类别数，**必须与训练一致** |
| `--score 0.25` / `--nms 0.7` | 置信度 / NMS 阈值 |
| `--out` | 输出路径（建议全 ASCII） |
| `--max-frames N` | 只跑前 N 帧 |
| `--bpu-cores 0,1` | 用几个 BPU 核 |
| `--screen 1280x800` | 全屏显示的屏幕分辨率 |

## 换模型：重新编译

在 **x86 Linux**（AutoDL / VMware Ubuntu 都行，**不能**在板子上编译）执行：

```bash
# 一次性环境（Python 3.10，工具链只支持 3.10）
sh convert/setup_conda_vm.sh
export PATH=$HOME/miniconda3/bin:$PATH
hb_mapper --version        # 出现版本号才继续

# 导出 ONNX（在训练环境里，替换成你的 best.pt）
python3 convert/export_monkey_patch.py --pt best.pt

# 量化编译
sh convert/convert_on_linux.sh
# 产物：output/best_bayese_640x640_nv12.bin
```

然后 `scp` 到板子 `model/` 目录即可。

> ⚠️ 必须用官方 `export_monkey_patch.py` 导出（10 个输出：3 尺度 × [cls, box, mask_coeff] + proto）。
> 普通 `YOLO.export()` 得到的是 `(1,50,8400)+(1,32,160,160)`，板端后处理对不上。

## 模型 IO 规格

**输入**：`images [1,3,640,640]` float32 RGB NCHW，运行时喂 NV12，`scale=1/255`

**输出**（10 个，顺序固定）：

| idx | shape | 含义 |
| --- | --- | --- |
| 0/3/6 | (1,80,80,14) / (1,40,40,14) / (1,20,20,14) | 分类 logits（14 类） |
| 1/4/7 | (1,·,·,64) | 检测框（4 边 × 16 bin DFL） |
| 2/5/8 | (1,·,·,32) | 掩码系数 |
| 9 | (1,160,160,32) | proto（掩码原型） |

**14 类顺序**（错一个位就全错）：

```
0 traffic_red      1 traffic_yellow   2 traffic_green   3 vehicle
4 person           5 zebra_crossing   6 center_dashline 7 solidline
8 left_arrow       9 right_arrow     10 straight_left_arrow
11 straight_right_arrow 12 straight_arrow 13 bicycle
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| `No module named hbm_runtime` | RDK OS < 3.5.0，先升级系统 |
| `hb_mapper: command not found` | 没装 `rdkx5-yolo-mapper` 或没激活 Python 3.10 环境 |
| `Cannot open display` | `export DISPLAY=:0` + `export XAUTHORITY=$HOME/.Xauthority` |
| 提示找不到 `QT_QPA_PLATFORM` | `export QT_QPA_PLATFORM=xcb` |
| 视频写不出来 | `--out` 用纯英文路径 |
| 转换报 O3 不支持 | `--optimize-level O2` |
| `pkill` 把自己杀掉了 | 用 `pkill -f '[r]dk_stream.py'`（方括号技巧） |

更多细节见 [docs/部署说明.md](docs/部署说明.md)。

## 许可与合规

- `convert/export_monkey_patch.py`、`convert/mapper.py` 来自
  [D-Robotics/rdk_model_zoo](https://github.com/D-Robotics/rdk_model_zoo)（Apache-2.0），保留原始版权头。
- 本仓库其余脚本：MIT。
- ⚠️ **模型权重**由 [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) 训练并导出，
  权重及其派生模型受 **AGPL-3.0** 约束。商用或闭源分发请自行评估，或购买 Ultralytics 商业许可。

## 致谢

- [D-Robotics RDK 文档](https://developer.d-robotics.cc/) / [rdk_model_zoo](https://github.com/D-Robotics/rdk_model_zoo)
- [Ultralytics](https://github.com/ultralytics/ultralytics)
