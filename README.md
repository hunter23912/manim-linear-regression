# 线性回归 · 从散点到最小二乘法

给定一组身高数据，怎样确定哪条直线更贴近这些点？这段 Manim 动画先把表格变成散点图，再把每个点到直线的纵向误差画出来，推导如何选择直线的参数。

**[观看或下载完整视频](./线性回归.mp4)**（约 75 MB） · [场景源码](./he_Mymath.py) · [另一节微课《运动中的三角函数》](https://github.com/hunter23912/manim-trigonometric-function)

[![线性回归视频封面](./线性回归-封面.jpg)](./线性回归.mp4)

## 带着问题看动画

| 问题 | 在 `he_Mymath.py` 中查看 |
| --- | --- |
| 表格里的两列数据怎样映射成坐标？ | [Tables](./he_Mymath.py#L208) 展示父辈与子辈身高，并转成散点图。 |
| 直线对每个点的预测差了多少？ | [DescribeMath](./he_Mymath.py#L446) 从拟合直线和残差过渡到最小二乘目标。 |
| 如何寻找使误差平方和最小的参数？ | [Der_b](./he_Mymath.py#L802) 继续推导参数。 |

可以在播放时暂停，试着画两条候选直线。对同一组点，逐个计算实际值与预测值之差的平方，再把它们加起来。总和较小的那条线更符合这个优化目标。

## 公式勘误

设拟合直线为 $\hat{y}=a+bx$。当横坐标不全相同时，带截距的最小二乘解为

$$
b=\frac{\sum_{i=1}^{n}x_i y_i-n\bar{x}\bar{y}}{\sum_{i=1}^{n}x_i^2-n\bar{x}^2},\qquad a=\bar{y}-b\bar{x}.
$$

原版 `Der_b` 最后一帧的斜率分子漏写了 $-n\bar{x}\bar{y}$。场景源码已修正，仓库保留了原版视频。用 $(1,3)$、$(2,5)$ 和 $(3,7)$ 代入可以核对结果，斜率为 2，截距为 1。

## 渲染一个场景

项目的回归动画集中在 `he_Mymath.py`。仓库中的 [main.py](main.py) 收录了其他几何动画练习。

准备 Manim Community 环境、LaTeX 与 `dvisvgm`。脚本还导入了 `manim_play_timeline`、`manim_fonts`、`numpy` 和 `colour`。请在同一 Python 环境中安装这些依赖，或按本地 Manim 版本调整导入。部分中文文本显式指定了微软雅黑。

```sh
python -m manim -ql he_Mymath.py Tables
```

把末尾的场景名改为 `DescribeMath` 或 `Der_b` 即可分别预览对应段落。原仓库没有锁定依赖版本，复现时建议先渲染一个场景确认字体和公式显示。
