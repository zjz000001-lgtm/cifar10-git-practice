# cifar10-git-practice

# CIFAR-10 GitHub 实操

- 班级：机器241（科创）
- 姓名：曾吉洲
- 学号：3240770164

## 项目介绍

本项目用于 GitHub 入门实操，
包含 CIFAR-10 图像分类实验。

## 第三次课作业 · 在 CIFAR-10 上学习对抗样本

- [实验 Notebook（含运行输出）](cifar10_fgsm.ipynb)
- [课堂记录单](课堂记录单.md)
- [扰动前后对照图](fgsm_before_after.png) · [扰动后仍判对的对照图](fgsm_still_correct.png)

在项目目录安装依赖后打开 Notebook，选择 Python 3 内核并运行全部单元。

```bash
python -m pip install -r requirements-fgsm.txt
jupyter notebook cifar10_fgsm.ipynb
```

实验直接加载第一次课训练保存的 `cifar_net.pt`，在 CPU 上运行。首次运行时，TorchVision 将 CIFAR-10 下载到 `data/`。也可以将[官方 Python 版数据压缩包](https://cave.cs.toronto.edu/kriz/cifar-10-python.tar.gz)放入 `data/`，再运行 Notebook 解包。

QQ 作业上传项目 ZIP。压缩包保留 Notebook 的运行输出、记录单和配图，并排除 `data/` 及 CIFAR-10 数据压缩包和解包目录。


