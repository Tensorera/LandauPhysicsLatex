## 题面

> [中文第 6 卷 · §54 · 第 2 题 · 原书 PDF 第 251 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s54-problems.tex) / [英文第 6 卷 · §54 · 第 2 题 · 原书 PDF 第 226 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s54-problems.tex)

设普朗特数 $Pr$ 很大，湍流边界层的温度分布满足对数律 (54.4)。求其中函数 $f(Pr)$ 的渐近规律。

## 解答

### 解题思路

$f(Pr)$ 表示从壁面到对数区时累积的无量纲温差中与 $Pr$ 有关的部分。先找出湍流热扩散开始赶上分子热扩散的壁面距离，再用该处附近的热阻估计这段温差。

### 分子热扩散与湍流热扩散的交界

记 $v_*=\sqrt{\tau_w/\rho}$ 为摩擦速度，其中 $\tau_w$ 为壁面剪切应力的大小，$\rho$ 为流体密度。取黏性长度 $y_0\sim\nu/v_*$，其中 $\nu$ 为运动黏度。在黏性底层中，距壁面 $y$ 处的法向湍动速度量级为 $v_*(y/y_0)^2$，相应的湍流尺度量级为 $y^2/y_0$。两者相乘给出法向湍流热扩散率

$$
\chi_{\mathrm{turb}}
\sim v_*\left(\frac{y}{y_0}\right)^2\frac{y^2}{y_0}
\sim \nu\left(\frac{y}{y_0}\right)^4.
$$

设 $y_1$ 处的湍流热扩散率与分子热扩散率 $\chi=\nu/Pr$ 同阶，则

$$
\nu\left(\frac{y_1}{y_0}\right)^4\sim\frac{\nu}{Pr},
\qquad
y_1\sim y_0Pr^{-1/4}.
$$

所给英文材料中的 $Pr^{-1}$ 与四次方关系不符，后面残缺的幂次也可由下述温差估算确定。

### 黏性底层温差与对数律常数

取热流 $q$ 沿离壁方向为正，以 $T_w$ 表示壁温。近壁区的总法向热流可视为常量。将分子与湍流热扩散率相加，写成

$$
q\simeq-\rho c_p(\chi+\chi_{\mathrm{turb}})\frac{\mathrm dT}{\mathrm dy},
$$

其中 $c_p$ 是定压比热容。用 $\chi_{\mathrm{turb}}/\chi\sim(y/y_1)^4$ 估算壁面到黏性底层外缘的温差，有

$$
T_w-T(y_0)
\sim\frac{q y_1}{\rho c_p\chi}
\int_0^{y_0/y_1}\frac{\mathrm dz}{1+z^4}.
$$

当 $Pr$ 很大时，$y_0/y_1$ 很大，积分趋于有限的常数。这说明主导温差的热阻集中在厚度为 $y_1$ 量级的区域。以对数律的温度尺度 $q/(\rho c_p v_*)$ 把这段温差无量纲化，得到

$$
\frac{v_*y_1}{\chi}
\sim \frac{\nu}{\chi}Pr^{-1/4}
=Pr^{3/4}.
$$

因此，对数温度分布中与 $Pr$ 有关的加性项的主导规律为

$$
f(Pr)\sim C\,Pr^{3/4}\qquad(Pr\to\infty).
$$

黏性底层的量级估计确定了指数，数值系数 $C$ 需要更具体的近壁热输运模型。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to what was said in §42, the transverse velocity in the viscous sublayer is of the order of $v_{*}(y/y_{0})^{2}$ , while the scale of the turbulence is of the order of $y^{2}/y_{0}$ . The turbulent thermometric conductivity is therefore

$$
\chi_ {\text { t   u   r   b }} \sim v _ {*} y _ {0} (y / y _ {0}) ^ {4} \sim v (y / y _ {0}) ^ {4}
$$

(where we have used the relation (42.5)); $\chi_{\mathrm{turb}}$ is comparable in magnitude with the ordinary coefficient $\chi$ at distances $y_{1} \sim y_{0}\mathrm{P}^{-1}$ . Since $\chi_{\mathrm{turb}}$ increases very rapidly with $y_{1}$ it is clear that most of the temperature change in the viscous sublayer occurs over distances from the wall of the order of $y_{1}$ , and may be supposed proportional to $y_{1}$ , being in order of magnitude $qy_{1}/\kappa \sim qy_{0}/\kappa \mathrm{P}^{\mathrm{i}} \sim q\mathrm{P}^{\mathrm{i}}/\rho c_p v_*$ . Comparing with formula (54.4), we see that function $f(\mathrm{P})$ is a numerical constant times $\mathrm{P}^{\mathrm{i}}$ .

---
