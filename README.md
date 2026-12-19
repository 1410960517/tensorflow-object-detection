# TensorFlow 物体检测

基于 **TensorFlow 1.x** 与预训练模型 **SSD MobileNet v1 COCO** 的物体检测示例项目。项目包含三种常见使用场景：单张图片推理、摄像头实时检测、视频文件逐帧检测并导出结果视频。

## 功能

- **图片检测**（`main_1.py`）：读取 `test_images/` 下的图片，输出带检测框和类别标签的结果图。
- **摄像头实时检测**（`main_2.py`）：调用本机摄像头（设备 0），实时显示检测结果，按 `q` 退出。
- **视频文件检测**（`main_3.py`）：读取 `绝地逃亡.mov`，逐帧检测后写出 `output.mov`。
- 使用 COCO 数据集的 **90 个类别**，可直接识别人、车、动物、日常物品等常见目标。

## 检测效果

| 示例 | 效果 |
| --- | --- |
| 图片一 | ![图片检测结果一](imgs/TensorFlow物体检测结果（一）.png) |
| 图片二 | ![图片检测结果二](imgs/TensorFlow物体检测结果（二）.png) |
| 电影片段 | ![电影片段检测结果](imgs/《绝地逃亡》物体检测.png) |

## 目录结构

```
.
├── main_1.py                          # 图片检测
├── main_2.py                          # 摄像头实时检测
├── main_3.py                          # 视频文件检测
├── requirements.txt                   # Python 依赖
├── imgs/                              # 效果截图
├── test_images/                       # 测试图片
│   ├── image1.jpg
│   └── image2.jpg
├── ssd_mobilenet_v1_coco_2017_11_17/  # 预训练模型
│   ├── frozen_inference_graph.pb      # 冻结的推理图（约 29 MB）
│   └── mscoco_label_map.pbtxt         # COCO 类别标签映射
├── utils/                             # 标签解析与可视化工具
│   ├── label_map_util.py
│   └── visualization_utils.py
├── 绝地逃亡.mov                       # 示例输入视频（约 13 MB）
└── output.mov                         # 示例输出视频（约 53 MB）
```

## 环境要求

- Python 3.6 / 3.7（TensorFlow 1.x 对这些版本支持最好）
- TensorFlow 1.x（代码使用 `tf.Session`、`tf.GraphDef`、`tf.gfile` 等 1.x API）
- NumPy、Pillow、Matplotlib、OpenCV、six

> 注意：本项目是基于 **TensorFlow 1.x** 的老式实现，不能直接在 TensorFlow 2.x 上运行。若必须使用 TF 2.x，需要把 1.x API 迁移到 `tf.compat.v1` 并关闭 eager mode。

## 安装

```bash
# 进入项目目录后
pip install -r requirements.txt
```

`requirements.txt` 中的 TensorFlow 版本可按本机 Python 版本调整，例如 Python 3.7 可用：

```bash
pip install tensorflow==1.15.0
```

## 使用

**请从项目根目录运行**，脚本中的模型、标签和测试图片都使用相对路径。

### 1. 图片检测

```bash
python main_1.py
```

会依次处理 `test_images/image1.jpg` 和 `test_images/image2.jpg`，并用 Matplotlib 窗口显示结果。如需检测自己的图片，修改脚本中的 `TEST_IMAGE_PATHS` 列表即可。

### 2. 摄像头实时检测

```bash
python main_2.py
```

打开默认摄像头（`cv2.VideoCapture(0)`）进行实时检测，按 `q` 键退出。若电脑有多个摄像头，可把参数改成对应的设备序号。

### 3. 视频文件检测

```bash
python main_3.py
```

读取当前目录下的 `绝地逃亡.mov`，生成 `output.mov`。脚本中的 `cv2.VideoWriter('output.mov', -1, ...)` 使用系统默认编码器；如果输出的视频无法播放，可改为指定编码器，例如 `cv2.VideoWriter_fourcc(*'mp4v')` 并保存为 `.mp4`。

## 模型说明

- 模型名称：`ssd_mobilenet_v1_coco_2017_11_17`
- 来源：TensorFlow Object Detection API 官方预训练模型，在 COCO 数据集上训练
- 类别数：90
- 原始下载地址：<https://storage.googleapis.com/download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_2017_11_17.tar.gz>

模型文件 `frozen_inference_graph.pb` 为冻结图，可直接加载推理，无需重新训练。若要替换成其他模型，请同时修改三个脚本里的 `PATH_TO_CKPT`、`PATH_TO_LABELS` 和 `NUM_CLASSES`。

## 大文件说明

仓库中包含预训练模型（约 29 MB）、示例输入视频（约 13 MB）和输出视频（约 53 MB）。如果只需要运行代码，模型文件是必需的；两段视频仅用于演示 `main_3.py`，可以删除或用任意本地视频替代，只要同步修改脚本中的文件名即可。

## 代码来源

`utils/visualization_utils.py` 与 `utils/label_map_util.py` 改编自 TensorFlow Object Detection API 官方示例，遵循 Apache License 2.0 开源协议。其余脚本为本项目的演示代码。
