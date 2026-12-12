## 题面

> [中文第 2 卷 · §73 · 第 3 题 · 原书 PDF 第 234 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s73-problems.tex)

求质量为 $m$、电荷为 $e$ 的粒子在圆偏振平面电磁波中作稳定周期运动时的辐射功率。采用高斯单位制。波的角频率为 $\omega$，电场大小为 $E_0$。这里的稳定运动指 §48 习题3所取的圆周运动，粒子在所选参考系中没有沿波传播方向的漂移。用给定波场所决定的轨道计算辐射。

## 解答

### 解题思路

圆周轨道上，动量大小由横向电场的振幅和转动频率决定。先用洛伦兹力求出这一动量，再将它换算为辐射功率中的洛伦兹因子。

### 圆周运动的动量与辐射功率

取波沿 $x$ 轴传播，波相位为 $\omega(t-x/c)$。圆周轨道位于固定的 $x$ 平面内，电场在该平面内以角频率 $\omega$ 转动。波的磁场为 $\mathbf H=\hat{\mathbf x}\times\mathbf E$。积分 $\dot{\mathbf p}=e\mathbf E$ 并取圆周轨道，可得 $\mathbf p$ 与 $\mathbf E$ 垂直、与 $\mathbf H$ 共线。于是磁力 $\frac ec\mathbf v\times\mathbf H$ 确实为零，上述运动自洽，而且

$$
p=\frac{|e|E_0}{\omega},
\qquad
\gamma^2=1+\frac{p^2}{m^2c^2}
=1+\left(\frac{eE_0}{mc\omega}\right)^2.
$$

这里 $\mathcal E=\gamma mc^2$ 是包含静能的总能量，动能为 $(\gamma-1)mc^2$。由于力与速度垂直，横向加速度的大小为 $|e|E_0/(\gamma m)$。代入利纳德公式的横向项，得到恒定的辐射功率

$$
\boxed{\displaystyle
I=\frac{2e^4E_0^2}{3m^2c^3}
\left[1+\left(\frac{eE_0}{mc\omega}\right)^2\right].}
$$

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：按照 §48 习题 3 的结果，该粒子在圆上运动，且其速度在每一时刻平行于 H 垂直于 E. 它的动能是

$$
\frac {m c ^ {2}}{\sqrt {1 - v ^ {2} / c ^ {2}}} = c \sqrt {p ^ {2} + m ^ {2} c ^ {2}} = c \gamma
$$

① 对于 $v \sim c$ ，仅当碰撞参量 $\rho \sim e^2 / mc^2$ 时，较大角的偏转才能发生，一般来说这是不能作经典处理的。

(式中我们用了所引习题的符号). 从 (73.7) 式我们得到辐射强度:

$$
I = \frac {2 e ^ {4}}{3 m ^ {2} c ^ {3}} \frac {\pmb {E} ^ {2}}{1 - v ^ {2} / c ^ {2}} = \frac {2 e ^ {4} E _ {0} ^ {2}}{3 m ^ {2} c ^ {3}} \left[ 1 + \left(\frac {e E _ {0}}{m c \omega}\right) ^ {2} \right].
$$

---
