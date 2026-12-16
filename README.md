
## 环境与数据

Python 3.10以上；建议使用匹配的 PyTorch / torchvision GPU发行版，安装 `pip install -r requirements.txt`。几何导出独立使用 Blender 5.3.0；网络环境不必安装 bpy。VGG19 首次运行从 torchvision 下载 ImageNet 权重，也可事先将官方权重放到 PyTorch hub checkpoints 缓存。此权重仅是固定风格特征网络，不是水墨外观网络的训练权重。

默认数据位置为 `E:/返修/2/test`，在 `configs/paper.json` 可修改。工程为 `data/030_0020_A/030_0020_A.anim.blend`，参考图为 `data/Chinese_art_dataset/style_images`。先解压现有原始数据并保持 Blender 库依赖路径。压缩包不重复包含数据集、旧实验结果及旧脚本。

在本代码包根目录执行下列命令（PowerShell，修改 Blender 可执行文件路径）：

```powershell
& 'C:/Program Files/Blender Foundation/Blender 5.3/blender.exe' --background --python tools/export_geometry.py -- --blend 'E:/返修/2/test/data/030_0020_A/030_0020_A.anim.blend' --start 101 --end 170 --width 1024 --height 429 --out work/geometry --render-rgb
python -m ink.pipeline train --geometry work/geometry --out checkpoints/seed17
python -m ink.pipeline infer --geometry work/geometry --checkpoint checkpoints/seed17/best.pt --reference 'E:/返修/2/test/data/Chinese_art_dataset/style_images/xishan.jpg' --out runs/xishan --start 151 --end 170 --paper
```

不加 `--paper` 使用纯色画布。推理必须提供训练后的 checkpoint，不允许悄悄用随机初始化网络输出。导出器中的 RGB 数组是诊断材质色，网络加载时强制读取真实渲染的同名 `_rgb.png`，缺失时直接报错。

## 方法与代码对应

| 论文内容 | 实现 |
| --- | --- |
| 式1、式2；像素中心采样、线性相机深度 | `tools/export_geometry.py`, `ink/geometry.py` |
| 对象/面/重心坐标持久身份、参考面切向、式3雅可比 | `ink/state.py`, `ink/geometry.py` |
| 结构线4像素、填充8像素采样；邻接表面去重 | `ink/state.py` |
| 遮挡缓存、重新显露恢复、拓扑失效及新ID | `ink/state.py` |
| 法线3、深度梯度2、曲率1、颜色3、类别1维 | `ink/render.py` |
| VGG19 relu4_1 GAP 512维；两层128维MLP | `ink/networks.py` |
| 表面支撑采样、逐像素深度门控、深度和ID排序 | `ink/render.py` |
| 式4纸纹分层，式5—8损失 | `ink/render.py`, `ink/networks.py` |
| 1000步单帧初始化；2000步8帧窗口、2帧预热 | `ink/pipeline.py` |

几何同时保存对象局部顶点及 T，以及预先变换的世界顶点；运行时直接使用世界顶点，避免对象变换重复施加。像素坐标左上为原点，x右、y下、z前。对应掩码由几何独立生成，区分持续可见、显露和身份失效。缓存默认不淘汰，保留至片段结束；每个训练窗口、验证参考、推理调用均新建状态。

笔触覆盖使用当前 G-buffer 可见三角面的重心表面采样点，将其映射到该笔触建立时的参考网格及切平面，求模板坐标；支持区域限定于邻接面，并逐像素投影检验。相比仅用锚点深度的二维椭圆，可处理曲面上的局部支撑和前景遮挡。栅格化逐笔触合成，优先便于检查方法，尚未进行CUDA融合优化；1024×429的全量训练可能较慢，显存取决于笔触数量与窗口内计算图。

## 检查

```powershell
python -m compileall -q ink tools tests
python -m unittest discover -s tests -v
```

测试仅使用人工小网格，不读取实际训练帧、不下载权重、不生成动画。未运行论文实验，不保证文中数值、视觉效果或速度。`run.json` 保存配置、权重SHA256、逐帧缓存事件和耗时；逐帧NPZ保存ID、表面锚点、状态、失效原因、物体颜色和透明度。

## 本次交付验证记录

已通过全部源码语法编译检查及4项人工小网格测试：恒等往返对应、解析雅可比对比有限差分、跨遮挡ID恢复与拓扑失效、表面栅格化背景裁剪及梯度回传。未执行数据集几何导出、训练或推理。几何导出和VGG外部权重加载仍需在实际运行环境验证。导出器与VGG/MLP损失基础代码沿用所给数据目录中的早期实现，经修改接入新的表面状态、支撑栅格化和完整窗口训练流程；不包含旧实验脚本或模拟结果。
