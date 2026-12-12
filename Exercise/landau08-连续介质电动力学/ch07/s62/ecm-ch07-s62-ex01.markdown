## 题面

> [中文第 8 卷 · §62 · 第 1 题 · 原书 PDF 第 286 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s62-problems.tex) / [英文第 8 卷 · §62 · 第 1 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s62-problems.tex)

两个电感耦合的准恒定电流回路分别含有自感 $L_1,L_2$ 和电容 $C_1,C_2$，互感为 $L_{12}$。忽略回路的电阻 $R_1,R_2$，求系统电振荡的本征频率。采用高斯单位制，电感在回路方程中以 $L/c^2$ 出现。

## 解答

### 解题思路

自由振荡时两个回路都没有外加电动势，但互感使一个回路的电流变化进入另一个回路的电压方程。用电容电荷作为未知量，把非零振幅的存在条件写成关于 $\omega^2$ 的方程。

### 回路方程和本征频率

选定两个回路的正向，记 $Q_1,Q_2$ 为电容电荷，并使正向电流满足 $I_j=\dot Q_j$。互感 $L_{12}$ 的符号随回路正向的选取而定。基尔霍夫电压方程为

$$
\frac{L_1\ddot Q_1+L_{12}\ddot Q_2}{c^2}+\frac{Q_1}{C_1}=0,\qquad
\frac{L_{12}\ddot Q_1+L_2\ddot Q_2}{c^2}+\frac{Q_2}{C_2}=0.
$$

代入 $Q_j=q_j e^{-i\omega t}$，令 $X=\omega^2/c^2$。振幅 $q_1,q_2$ 有非零解的条件是

$$
\left(\frac{1}{C_1}-L_1X\right)
\left(\frac{1}{C_2}-L_2X\right)-L_{12}^2X^2=0.
$$

记 $\Delta=L_1L_2-L_{12}^2$，乘以 $C_1C_2$ 后得到

$$
C_1C_2\Delta X^2-(L_1C_1+L_2C_2)X+1=0.
$$

当电感矩阵正定，即 $L_1,L_2>0$ 且 $\Delta>0$ 时，两个正本征频率为下式的正平方根。分子取减号给出较低频率。

$$
\boxed{
\omega_{1,2}^2=
c^2\frac{L_1C_1+L_2C_2
\mp\sqrt{(L_1C_1-L_2C_2)^2+4C_1C_2L_{12}^2}}
{2C_1C_2(L_1L_2-L_{12}^2)}
}.
$$

判别式非负。对正电容，二次方程两根的和与积均为正，因此两个 $\omega^2$ 都为正。$\Delta>0$ 对应任意非零电流组合都有正的磁场能量；这是无电阻模型给出两个实振荡频率所用的物理条件。当 $L_{12}\to0$ 时，行列式分解为两个独立因子，频率分别回到 $c/\sqrt{L_1C_1}$ 和 $c/\sqrt{L_2C_2}$，高低顺序由两者的大小决定。若形式上取完全耦合的理想极限 $\Delta=0$，频率方程降为一次，模型只给出一个有限的本征频率 $\omega=c/\sqrt{L_1C_1+L_2C_2}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required frequencies are determined from the condition

$$
\det | Z _ {a b} | = Z _ {1 1} Z _ {2 2} - Z _ {1 2} ^ {2} = 0,
$$

where

$$
Z _ {1 1} = - i \left(\frac {\omega}{c ^ {2}} L _ {1} - \frac {1}{\omega C _ {1}}\right), \quad Z _ {2 2} = - i \left(\frac {\omega}{c ^ {2}} L _ {2} - \frac {1}{\omega C _ {2}}\right), \quad Z _ {1 2} = - \frac {i \omega}{c ^ {2}} L _ {1 2}.
$$

Calculation gives

$$
\omega_ {1, 2} ^ {2} = c ^ {2} \frac {L _ {1} C _ {1} + L _ {2} C _ {2} \mp \sqrt {\left[ (L _ {1} C _ {1} - L _ {2} C _ {2}) ^ {2} + 4 C _ {1} C _ {2} L _ {1 2} {} ^ {2} \right]}}{2 C _ {1} C _ {2} (L _ {1} L _ {2} - L _ {1 2} {} ^ {2})},
$$

Both frequencies are purely real, owing to the fact that $R_{1}$ and $R_{2}$ have been neglected. As $L_{12} \to 0, \omega_{1}$ and $\omega_{2}$ tend to $c / \sqrt{(L_1C_1)}$ and $c / \sqrt{(L_2C_2)}$ . These are the frequencies for the two circuits separately.

---
