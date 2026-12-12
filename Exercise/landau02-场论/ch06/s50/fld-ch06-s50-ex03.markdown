## 题面

> [中文第 2 卷 · §50 · 第 3 题 · 原书 PDF 第 153 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s50-problems.tex) / [英文第 2 卷 · §50 · 第 3 题 · 原书 PDF 第 136 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s50-problems.tex)

求横截面内的 $y,z$ 坐标轴转过角度 $\varphi$ 时，斯托克斯参数的变换法则。

## 解答

### 解题思路

斯托克斯参数 $\xi_1,\xi_3$ 分别来自偏振矩阵非对角元的实部和两个对角元之差。先写出电场分量在新坐标轴上的投影，再由这些投影计算新矩阵的分量。

### 偏振矩阵在旋转坐标轴上的分量

设 $E_y,E_z$ 是电场的复振幅，$J=\langle |E_y|^2+|E_z|^2\rangle$ 是总强度。取归一化偏振矩阵 $\rho_{\alpha\beta}=\langle E_\alpha E_\beta^*\rangle/J$，写成

$$
\rho=\frac12
\begin{pmatrix}
1+\xi_3 & \xi_1-\mathrm{i}\xi_2\\
\xi_1+\mathrm{i}\xi_2 & 1-\xi_3
\end{pmatrix}.
$$

为固定转角的正向，令新基矢为 $\hat{\boldsymbol y}'=c_\varphi\hat{\boldsymbol y}-s_\varphi\hat{\boldsymbol z}$、$\hat{\boldsymbol z}'=s_\varphi\hat{\boldsymbol y}+c_\varphi\hat{\boldsymbol z}$，其中 $c_\varphi=\cos\varphi$，$s_\varphi=\sin\varphi$。因此 $E_y'=c_\varphi E_y-s_\varphi E_z$，$E_z'=s_\varphi E_y+c_\varphi E_z$。总强度 $J$ 在旋转下保持不变。代入偏振矩阵的定义，得到

$$
\begin{aligned}
2\rho'_{yz}
&=2c_\varphi s_\varphi(\rho_{yy}-\rho_{zz})
  +2c_\varphi^2\rho_{yz}-2s_\varphi^2\rho_{zy}\\
&=\xi_3\sin 2\varphi+\xi_1\cos 2\varphi-\mathrm{i}\xi_2,\\
\rho'_{yy}-\rho'_{zz}
&=(c_\varphi^2-s_\varphi^2)(\rho_{yy}-\rho_{zz})
  -2c_\varphi s_\varphi(\rho_{yz}+\rho_{zy})\\
&=\xi_3\cos 2\varphi-\xi_1\sin 2\varphi.
\end{aligned}
$$

于是

$$
\boxed{
\begin{aligned}
\xi'_1&=\xi_1\cos 2\varphi+\xi_3\sin 2\varphi,\\
\xi'_3&=-\xi_1\sin 2\varphi+\xi_3\cos 2\varphi,\\
\xi'_2&=\xi_2 .
\end{aligned}}
$$

若取从 $y$ 轴转向 $z$ 轴为正，即 $\hat{\boldsymbol y}'=\cos\varphi\,\hat{\boldsymbol y}+\sin\varphi\,\hat{\boldsymbol z}$，就在上式中代入 $-\varphi$。用这一正向约定，变换法则为

$$
\boxed{
\xi'_1=\xi_1\cos 2\varphi-\xi_3\sin 2\varphi,\qquad
\xi'_3=\xi_1\sin 2\varphi+\xi_3\cos 2\varphi,\qquad
\xi'_2=\xi_2 .
}
$$

例如，原来沿 $y$ 轴的线偏振光有 $\xi_3=1$、$\xi_1=0$。新 $y$ 轴朝 $z$ 轴转过 $45^\circ$ 后，两个新分量等大反号，故 $\xi'_1=-1$，与后一组公式一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The law is determined by the connection of the Stokes parameters to the components of the two-dimensional tensor in the yz plane, and is given by the formulas

$$
\xi_ {1} ^ {\prime} = \xi_ {1} \cos 2 \phi - \xi_ {3} \sin 2 \phi , \quad \xi_ {3} ^ {\prime} = \xi_ {1} \sin 2 \phi + \xi_ {3} \cos 2 \phi , \quad \xi_ {2} ^ {\prime} = \xi_ {2}.
$$

[Source: The Classical Theory of Fields, §50, Problem 3, English PDF p. 136.]

---
