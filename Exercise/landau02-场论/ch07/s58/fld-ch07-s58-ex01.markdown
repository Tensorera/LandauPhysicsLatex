## 题面

> [中文第 2 卷 · §58 · 第 1 题 · 原书 PDF 第 176 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s58-problems.tex) / [英文第 2 卷 · §58 · 第 1 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s58-problems.tex)

用光阑截取一束平行光。求离光阑距离为 $l$ 处所能得到的光束最小宽度的数量级。

## 解答

### 解题思路

缩小孔径 $d$ 会让光束刚出光阑时更窄，却会增大衍射角。把孔径造成的初始宽度和传播距离 $l$ 后的衍射展宽放在一起估算，就能找到最佳孔径的量级。

### 最佳孔径与最小宽度

设波长为 $\lambda$，波数为 $k=2\pi/\lambda$。孔径把波场限制在宽度 $d$ 内，横向波数的展宽量级为 $\Delta k_\perp\sim 1/d$。在小角近似下，衍射角的量级是 $\Delta\theta\sim\Delta k_\perp/k\sim\lambda/d$，其中略去数量级无关的数值因子。传播距离 $l$ 后，衍射引起的横向展宽约为 $l\Delta\theta$，所以束宽可以估算为

$$
w(d)\sim d+\frac{\lambda l}{d}.
$$

两项同量级时，束宽达到最小量级。令 $d\sim\lambda l/d$，得到

$$
d_{\mathrm{opt}}\sim\sqrt{\lambda l},
\qquad
\boxed{w_{\min}\sim\sqrt{\lambda l}}.
$$

根号涵盖 $\lambda l$，结果具有长度量纲。通常取 $l\gg\lambda$，此时 $d_{\mathrm{opt}}\gg\lambda$，且最佳孔径对应的衍射角 $\sim\sqrt{\lambda/l}\ll1$，与前面的小角估算一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Denoting the size of the aperture in the diaphragm by $d$ , we have from (58.5) for the angle of deflection of the beam (the "diffraction angle"), $\lambda / d$ , so that the width of the beam is of order $d + (\lambda / d)l$ . The smallest value of this quantity $\sim \sqrt{\lambda}l$ .

[Source: The Classical Theory of Fields, §58, Problem 1, English PDF p. 157.]

---
