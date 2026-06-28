# 计算机视觉课程作业

## 作业目录

```text
.
├── home1/   # ResNet-18：CIFAR-10 从零训练与预训练微调
├── home2/   # Vision Transformer：从零实现、预训练微调、位置编码消融、DeiT 阅读
├── home3/   # CLIP、SAM 与多模态系统设计
└── home4/   # NeRF 论文精读报告
```

## Home1：ResNet-18 图像分类

任务内容：

- 使用 CIFAR-10 数据集从零训练 ResNet-18 变体。
- 加载 ImageNet 预训练 ResNet-18，并在 CIFAR-10 上微调。
- 对比两种训练方式的收敛速度、Loss 曲线、Accuracy 曲线和测试集表现。

主要结果：

| 实验 | 最终测试准确率 | 最佳测试准确率 |
| --- | ---: | ---: |
| 从零训练 ResNet-18 | 95.00% | 95.14% |
| 预训练 ResNet-18 微调 | 92.88% | 93.14% |

主要文件：

```text
home1/
├── src/                         # 训练与模型代码
├── outputs/                     # 曲线图、训练日志和结果汇总
├── reports/experiment_report.md # 实验报告
├── README.md
└── 提交清单.md
```

## Home2：Vision Transformer 实验

任务内容：

- 从零实现一个简化版 Vision Transformer，并在 MNIST 上端到端训练。
- 使用 `timm` 加载预训练 ViT，在 CIFAR-10 上进行微调。
- 对比 full finetune 与 linear probe 两种迁移策略。
- 进行位置编码消融实验，分析位置编码对 ViT 的作用。
- 阅读 DeiT 论文，并总结其数据高效训练和蒸馏机制。

主要结果：

| 实验 | 最终测试准确率 | 最佳测试准确率 |
| --- | ---: | ---: |
| ViT 从零训练 | 98.25% | 98.27% |
| timm 预训练 ViT 全参数微调 | 95.77% | 96.18% |
| timm linear probe | 81.58% | 81.85% |
| 有位置编码 | 98.25% | 98.27% |
| 无位置编码 | 96.21% | 96.50% |

主要文件：

```text
home2/
├── src/                             # ViT、训练、微调和消融代码
├── outputs/                         # 曲线图、日志和结果汇总
├── reports/vit_experiment_report.md # ViT 实验报告
├── reports/deit_reading_report.md   # DeiT 论文阅读报告
├── README.md
└── 材料索引.md
```

## Home3：CLIP、SAM 与多模态系统设计

任务内容：

- 使用 CLIP 对 CIFAR-10 的 10 个类别进行零样本分类。
- 统计整体准确率、每类准确率和主要混淆类别。
- 使用 SAM 进行点提示和框提示的交互式分割实验。
- 设计一个结合 SAM、CLIP 和 LLM 的“看图说话切东西”助手方案。

主要结果：

| 任务 | 结果 |
| --- | --- |
| CLIP 零样本分类 | CIFAR-10 测试集准确率 93.38% |
| SAM 点提示 | 能够分割苹果主体，但候选 mask 差异较明显 |
| SAM 框提示 | 分割结果更稳定，候选 mask 面积更接近 |
| 系统设计 | 完成 SAM + CLIP + LLM 的模块流程和难点分析 |

主要文件：

```text
home3/
├── src/                         # CLIP 与 SAM 实验代码
├── inputs/                      # SAM 示例图片
├── outputs/                     # CLIP 统计结果和 SAM mask 输出
├── reports/clip_report.md       # CLIP 实验报告
├── reports/sam_report.md        # SAM 分割分析报告
├── reports/system_design.md     # 多模态助手设计方案
├── README.md
└── 材料索引.md
```

## Home4：NeRF 论文精读

任务内容：

- 选择课后作业中的论文精读方向。
- 阅读 NeRF 原论文：`NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis`。
- 分析论文的研究背景、连续神经辐射场表示、可微体渲染、位置编码、分层采样、实验设计、消融结果和方法局限。

主要文件：

```text
home4/
├── NeRF论文精读报告_连续神经辐射场与新视角合成.pdf
├── README.md
└── references.md
```


## 运行环境

实验主要使用 Python 和 PyTorch。不同作业的依赖写在各自目录下的 `requirements.txt` 中。

常用依赖包括：

```text
torch
torchvision
timm
open_clip_torch
segment-anything
opencv-python
matplotlib
numpy
tqdm
```



## 结果说明

本仓库保留了主要实验输出，包括训练日志、准确率曲线、Loss 曲线、结果汇总、分割可视化和实验报告。数据集会在运行脚本时按需下载；SAM 实验如需重新运行，需要提前准备对应的 checkpoint 文件。
