## 题面

> [中文第 8 卷 · §120 · 第 2 题 · 原书 PDF 第 548 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s120-problems.tex) / [英文第 8 卷 · §120 · 第 2 题 · 原书 PDF 第 447 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s120-problems.tex)

光在由线型分子组成的气体中散射。分子沿轴向和垂直于轴向的极化率分别为 $\alpha_{\parallel}$ 和 $\alpha_{\perp}$。在分子的振动和电子态给定时，求各类散射的强度。

## 解答

### 解题思路

先把分子极化率分成标量部分和无迹部分。标量部分给出未移动瑞利线，无迹部分再按绕固定轴转动时的时间平均与周期变化分开，分别求出未移动背景和转动拉曼散射。

### 总散射和未移动瑞利线

设 $\mathbf u$ 是分子轴的单位矢量，$\Delta=\alpha_{\parallel}-\alpha_{\perp}$，$\bar\alpha=(\alpha_{\parallel}+2\alpha_{\perp})/3$。极化率张量为

$$
\alpha_{ij}
=\alpha_{\perp}\delta_{ij}+\Delta u_i u_j
=\bar\alpha\delta_{ij}
+\Delta\left(u_i u_j-\frac{\delta_{ij}}{3}\right).
$$

设 $N$ 为单位体积的分子数，$\omega$ 为入射光角频率，$c$ 为光速。用高斯单位制下的分子极化率，即诱导偶极矩满足 $p_i=\alpha_{ij}E_j$。对独立散射的分子，偶极辐射的角积分给出总散射系数 $h=N(8\pi\omega^4/3c^4)\langle|\boldsymbol\alpha\mathbf e|^2\rangle$，其中 $\mathbf e$ 为单位入射偏振矢量。在分子坐标系中作各向同性取向平均，$\langle e_i e_j^*\rangle=\delta_{ij}/3$，所以

$$
h_{\mathrm{total}}
=C\bigl(\alpha_{\parallel}^2+2\alpha_{\perp}^2\bigr),
\qquad
C=\frac{8\pi\omega^4N}{9c^4}.
$$

这里按题中的近似，对转动频移各分量使用同一个光学频率因子 $\omega^4$。标量张量 $\bar\alpha\delta_{ij}$ 不随分子转动，其平方范数为 $3\bar\alpha^2$，因而

$$
\boxed{
h_{\mathrm{undisp}}
=C\,\frac{(\alpha_{\parallel}+2\alpha_{\perp})^2}{3}
}.
$$

从张量中减去这部分后，余下的张量迹为零。英文 OCR 所示的 $1/2$ 若用于标量投影，会使余下张量仍有迹，正确系数为 $1/3$。

### 未移动背景和转动拉曼散射

在线型分子自由转动的经典图像中，设固定转轴的单位矢量为 $\mathbf a$，且 $\mathbf a\perp\mathbf u$。分子轴在垂直于 $\mathbf a$ 的平面内转动，因此一个周期内

$$
\overline{u_i u_j}=\frac{\delta_{ij}-a_i a_j}{2}.
$$

平均极化率沿转轴为 $\alpha_{\perp}$，沿垂直于转轴的两个方向均为 $(\alpha_{\parallel}+\alpha_{\perp})/2$。减去标量部分后，三个主值为 $-\Delta/3,\Delta/6,\Delta/6$。这个张量在一次自由转动中保持不变，但随分子转轴的取向而变，由此得到未移动线的各向异性背景

$$
\boxed{
h_{\mathrm{backg}}
=C\left[\left(-\frac{\Delta}{3}\right)^2+
2\left(\frac{\Delta}{6}\right)^2\right]
=C\,\frac{\Delta^2}{6}
}.
$$

周期变化部分的时间平均为零，故其与周期平均部分的交叉项在强度平均中消失。总强度扣除两种零频移贡献，得到转动拉曼散射的积分强度

$$
\boxed{
h_{\mathrm R}
=h_{\mathrm{total}}-h_{\mathrm{undisp}}-h_{\mathrm{backg}}
=C\,\frac{\Delta^2}{2}
}.
$$

当 $\alpha_{\parallel}=\alpha_{\perp}$ 时，未移动背景和转动拉曼散射同时消失。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The total intensity of scattered light (for given vibrational and electronic states of the molecules) includes the Rayleigh scattering and the rotational part of the Raman scattering. Since the scattering takes place independently at the individual molecules of the gas, the total extinction coefficient is most simply obtained from formula (92.4), by multiplying by the number of particles per unit volume N and replacing $|\alpha V|^{2}$ by $\frac{1}{3}\alpha_{\mathrm{R}}^{2} = \frac{1}{3}(\alpha_{\mathrm{I}}^{2} + 2\alpha_{\mathrm{L}}^{2})$ .

$$
h = \frac {8 \pi \omega^ {4} N}{9 c ^ {4}} (\alpha_ {\parallel} ^ {2} + 2 \alpha_ {\perp} ^ {2});\tag{1}
$$

the polarizabilities as defined here and in §92 differ by a factor V.

The undisplaced Rayleigh line is due to the scalar part of the polarizability, i.e. it is the same as if the polarizability tensor of the molecule were $\frac{1}{2}\alpha_{\mathrm{H}}\delta_{ik}$ . The same formula, (924), therefore gives

$$
h _ {\mathrm{undisp}} = \frac {8 \pi \omega^ {4} N}{2 7 c ^ {4}} (\alpha_ {\parallel} + 2 \alpha_ {\perp}) ^ {2}.\tag{2}
$$

The difference $h_{total}-h_{endsp}$ includes the background (scattering by anisotropy fluctuations) and the rotational Raman scattering. In order to separate the former, we must first average the polarizability tensor of the molecule with respect to rotation about some particular axis (perpendicular to the axis of the molecule). The polarizability along the axis of rotation averaged in this way is evidently $\alpha_{1}$ , and that along any direction in a plane perpendicular to the axis of rotation is $\frac{1}{2}(\alpha_{1}+\alpha_{4})$ . In other words, a molecule rotating about a given axis is to be regarded as a particle for which the principal values of the polarizability tensor are $\alpha_{1}, \frac{1}{2}(\alpha_{1}+\alpha_{4}), \frac{1}{2}(\alpha_{1}+\alpha_{5})$ . Using these, we calculate the symmetrical tensor $\alpha_{3}-\frac{1}{2}\alpha_{4}\delta_{\alpha}$ , whose trace is zero, and then a procedure similar to the derivation of formula (1) and (2) gives

$$
h _ {\mathrm{backg}} = \frac {8 \pi \omega^ {4} N}{9 c ^ {4}} \frac {(\alpha_ {\perp} - \alpha_ {\parallel}) ^ {2}}{6}.\tag{3}
$$

Finally, the intensity of the rotational Raman scattering is obtained by subtracting (2) and (3) from (1):

$$
h _ {R} = \frac {8 \pi \omega^ {4} N}{9 c ^ {4}} \frac {(\alpha_ {\perp} - \alpha_ {\parallel}) ^ {2}}{2}.
$$

---
