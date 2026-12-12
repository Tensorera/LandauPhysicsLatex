## 题面

> [中文第 2 卷 · §50 · 第 1 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s50-problems.tex) / [英文第 2 卷 · §50 · 第 1 题 · 原书 PDF 第 135 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s50-problems.tex)

将任意的部分偏振光分解为“自然光”和“偏振光”两部分。

## 解答

### 解题思路

自然光在两个横向方向上强度相同，对应偏振矩阵中与单位矩阵成比例的一项。减去这一项，直到剩余矩阵恰好只有一个非零特征值，剩下的光就具有确定的偏振态。

### 求自然光与完全偏振光的强度

在横向基底 $(y,z)$ 中，设 $J_{\alpha\beta}=\overline{E_{0\alpha}E_{0\beta}^*}$ 为偏振张量，横线表示统计平均，$J=\operatorname{tr}(J_{\alpha\beta})$ 为总强度。偏振矩阵是厄米半正定的，因为对任意复矢量 $\boldsymbol w$，相应的二次型是 $\overline{|\boldsymbol w^\dagger\boldsymbol E_0|^2}\ge 0$。若 $J>0$，定义归一化矩阵 $\rho=(J_{\alpha\beta})/J$，取斯托克斯参数的约定为

$$
\rho=\frac12
\begin{pmatrix}
1+\xi_3 & \xi_1-\mathrm i\xi_2\\
\xi_1+\mathrm i\xi_2 & 1-\xi_3
\end{pmatrix},
\qquad P=\sqrt{\xi_1^2+\xi_2^2+\xi_3^2}.
$$

由 $\operatorname{tr}\rho=1$ 和 $\det\rho=(1-P^2)/4$，求得 $\rho$ 的特征值为 $(1+P)/2$ 和 $(1-P)/2$。两者均非负，因此 $0\le P\le 1$。

自然光的强度记为 $J^{(\mathrm n)}$，完全偏振部分的复振幅记为 $\boldsymbol E_0^{(\mathrm p)}$，所求分解为

$$
(J_{\alpha\beta})=\frac{J^{(\mathrm n)}}{2}I+
  \boldsymbol E_0^{(\mathrm p)}\boldsymbol E_0^{(\mathrm p)\dagger}.
$$

右侧第二项至多为秩一，且必须半正定。从左侧减去 $J^{(\mathrm n)} I/2$，两个特征值都降低 $J^{(\mathrm n)}/2$。要使余项的一个特征值为零而另一个非负，减去的数必须等于原来的较小特征值。因此

$$
J^{(\mathrm n)}=J(1-P),\qquad
J^{(\mathrm p)}=|\boldsymbol E_0^{(\mathrm p)}|^2=JP.
$$

若 $P>0$，取 $\rho$ 的较大特征值对应的单位特征矢量 $\boldsymbol n_+$，即可取 $\boldsymbol E_0^{(\mathrm p)}=\sqrt{JP}\,\boldsymbol n_+$，整体相位可任取。$P=0$ 时全为自然光，$P=1$ 时全为完全偏振光。$J=0$ 时两部分强度都为零。

### 确定完全偏振部分的偏振椭圆

对完全偏振部分的矩阵取实部，得到

$$
C^{(\mathrm p)}=\frac{J}{2}
\begin{pmatrix}
P+\xi_3 & \xi_1\\
\xi_1 & P-\xi_3
\end{pmatrix}.
$$

该实对称矩阵的特征矢量给出偏振椭圆的轴向，特征值给出半轴的平方。它由 $\operatorname{Re}(J_{\alpha\beta})$ 减去恒等矩阵的倍数得到，因此两者可以选用同一组主轴。长、短半轴 $b_1\ge b_2\ge 0$ 满足

$$
b_{1,2}^2=\frac{J}{2}\left(P\pm\sqrt{\xi_1^2+\xi_3^2}\right),
\qquad
b_1^2+b_2^2=JP,\qquad 2b_1b_2=J|\xi_2|.
$$

在电场采用 $e^{-\mathrm i(\omega t-kx)}$ 的时间因子时，$\xi_2$ 的符号给出椭圆的转向。若用带符号的短半轴来表示转向，相应的有向乘积为 $J\xi_2$。中文解答的 $JP\xi_2$ 只有在其中的 $\xi_2$ 特指完全偏振部分自身的归一化参数时才成立，该参数等于这里的 $\xi_2/P$。

当 $\xi_1^2+\xi_3^2>0$ 时，长轴与 $y$ 轴的夹角 $\varphi$ 由

$$
2\varphi=\operatorname{atan2}(\xi_1,\xi_3)\pmod{2\pi}
$$

给出。英文解答的正切式把分子写成了 $\xi_2$。轴向由实对称矩阵的非对角元决定，因此分子应为 $\xi_1$。若 $P>0$ 且 $\xi_1=\xi_3=0$，完全偏振部分为圆偏振，轴向任意。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: This resolution means the representation of the tensor $J_{\alpha\beta}$ in the form

$$
J _ {\alpha \beta} = \frac {1}{2} J ^ {(n)} \delta_ {\alpha \beta} + E _ {0 \alpha} ^ {(p)} E _ {0 \beta} ^ {(p) *}.
$$

The first term corresponds to the natural, and the second to the polarized parts of the light. To determine the intensities of the parts we note that the determinant

$$
\left| J _ {\alpha \beta} - \frac {1}{2} J ^ {(n)} \delta_ {\alpha \beta} \right| = \left| E _ {0 \alpha} ^ {(p)} E _ {0 \beta} ^ {(p) *} \right| = 0.
$$

Writing $J_{\alpha \beta} = J_{\rho \alpha \beta}$ in the form (50.13) and solving the equation, we get

$$
J ^ {(n)} = J (1 - P).
$$

The intensity of the polarized part is $J^{(p)} = |\mathbf{E}_0^{(p)}|^2 = J - J^{(n)} = JP$ .

The polarized part of the light is in general an elliptically polarized wave, where the directions of the axes of the ellipse coincide with the principal axes of the tensor $S_{\alpha\beta}$ . The lengths $b_{1}$ and $b_{2}$ of the axes of the ellipse and the angle $\phi$ formed by the axis $b_{1}$ and the y axis are given by the equations:

$$
b _ {1} ^ {2} + b _ {2} ^ {2} = J P, \quad 2 b _ {1} b _ {2} = J \xi_ {2}, \quad \tan 2 \phi = \frac {\xi_ {2}}{\xi_ {3}}.
$$

[Source: The Classical Theory of Fields, §50, Problem 1, English PDF p. 135.]

---
