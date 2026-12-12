## 题面

> [中文第 10 卷 · §14 · 第 2 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex) / [英文第 10 卷 · §14 · 第 2 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex)

两根长为 $L$、半径分别为 $R_1$ 和 $R_2$ 的圆管在两端相接，形成闭合回路，其中 $R_1<R_2$。两个接点分别维持在 $T_1$ 和 $T_2$，且 $T_2>T_1$，温差很小。由于热滑移，气体在两管中建立稳态环流。求通过管道截面的总质量流率，并确定环流方向（图2）。

## 解答

### 解题思路

两根管有相同的端点压差和温差，但压差驱动的流量正比于 $R^4$，热滑移驱动的流量正比于 $R^2$。写出两管的流量，再用接点的质量守恒消去压差。

### 两支管的流量方程

两支管均以从冷端到热端为正方向。记 $\Delta T=T_2-T_1$、$\Delta P=P_2-P_1$，并在线性近似中用两支管共同的密度 $\rho$、黏度 $\eta$ 和热滑移系数 $\mu$。沿用第1题圆管的流量公式，积分后得到第 $i$ 根管的质量流率
$$
Q_i=-\frac{\rho\pi R_i^4}{8\eta L}\Delta P
+\frac{\rho\pi\mu R_i^2}{L}\Delta T,
\qquad i=1,2.
$$
稳态下任何接点都没有质量积累，故 $Q_1+Q_2=0$。由此
$$
\Delta P=8\eta\mu\,\Delta T\,
\frac{R_1^2+R_2^2}{R_1^4+R_2^4}.
$$
若沿闭合回路积分压强梯度，应先将各管的流量方程除以 $R_i^4$，因为压强梯度前的系数正比于 $R_i^4$。英文材料所列的 $R^2$ 与这一系数及所得流量公式不符。

### 环流大小和方向

将压差代入窄管的方程，
$$
\begin{aligned}
Q_1&=\frac{\rho\pi\mu}{L}\Delta T
\left[R_1^2-
\frac{R_1^4(R_1^2+R_2^2)}{R_1^4+R_2^4}\right]\\
&=\frac{\rho\pi\mu}{L}(T_2-T_1)
\frac{R_1^2R_2^2(R_2^2-R_1^2)}{R_1^4+R_2^4}.
\end{aligned}
$$
因此环流质量流率为
$$
\boxed{
Q=Q_1=-Q_2
=\frac{\rho\pi\mu}{L}(T_2-T_1)
\frac{R_1^2R_2^2(R_2^2-R_1^2)}{R_1^4+R_2^4}
}.
$$
当 $\mu>0$ 时，$Q_1>0$，气体沿窄管从冷端流向热端，沿宽管从热端流回冷端。两管等径时，上式给出零环流。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Dividing (1) in Problem 1 by $R^2$ and integrating along a closed contour formed by the two tubes, we have

$$
Q = \frac {\rho \mu \pi}{L} (T _ {2} - T _ {1}) (R _ {2} ^ {2} - R _ {1} ^ {2}) \frac {R _ {1} ^ {2} R _ {2} ^ {2}}{R _ {2} ^ {4} + R _ {1} ^ {4}}.
$$

The flow takes place in the direction shown in Fig. 2.

<!-- Source figure: PDF p. 64, v10_0001_0160, block 1061, bbox [397, 320, 585, 543] -->
FIG. 2.

---
