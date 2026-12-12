## 题面

> [中文第 8 卷 · §89 · 第 2 题 · 原书 PDF 第 399 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s89-problems.tex) / [英文第 8 卷 · §89 · 第 2 题 · 原书 PDF 第 323 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s89-problems.tex)

试确定浸入均匀、各向同性介质中的偶极辐射源，其辐射强度如何依赖于介质的介电常量 $\varepsilon$ 和磁导率 $\mu$。

## 解答

### 解题思路

在同一频率下比较介质和真空中的辐射，并保持外加源电流不变。把介质中的麦克斯韦方程化为真空形式后，波数和场幅的变化就可以分别算出，最后用波印廷矢量求强度。

### 场的缩放与辐射强度

采用高斯单位制，时间因子取 $e^{-i\omega t}$，设介质无吸收，且 $\varepsilon,\mu$ 为正实数。令 $\mathbf j_{\rm ex}$ 为外加电流密度的复振幅，则

$$
\nabla\times\mathbf E=\frac{i\omega\mu}{c}\mathbf H,\qquad
\nabla\times\mathbf H=-\frac{i\omega\varepsilon}{c}\mathbf E
+\frac{4\pi}{c}\mathbf j_{\rm ex}.
$$

记 $n=\sqrt{\varepsilon\mu}$，作代换

$$
\mathbf E=\sqrt{\frac{\mu}{\varepsilon}}\,\mathbf E',
\qquad \mathbf H=\mathbf H',\qquad \omega'=n\omega.
$$

于是 $\nabla\times\mathbf E'=i\omega'\mathbf H'/c$，$\nabla\times\mathbf H'=-i\omega'\mathbf E'/c+4\pi\mathbf j_{\rm ex}/c$。英文转录中写成 $c=\omega'/\sqrt{\varepsilon\mu}$ 的一处在量纲上不成立，代入旋度方程也可直接核实应为 $\omega'=n\omega$。

设 $\hat{\mathbf R}$ 为观测方向，$R$ 为观测距离，$k'=\omega'/c$。这组真空形式的方程给出波区矢量势

$$
\mathbf A'(\mathbf R)\simeq
\frac{e^{ik'R}}{cR}\int\mathbf j_{\rm ex}(\mathbf r)
e^{-ik'\hat{\mathbf R}\cdot\mathbf r}\,dV.
$$

在电偶极近似下，源的尺度远小于波长，积分中的指数取为 $1$。由电荷连续性方程，局域源满足 $\int\mathbf j_{\rm ex}\,dV=-i\omega\mathbf p$，其中 $\mathbf p$ 是电偶极矩。因此，在固定实际频率 $\omega$ 和电偶极矩 $\mathbf p$ 时，$\mathbf A'$ 与真空中的 $\mathbf A_0$ 只差传播相位。保留这个相位求旋度，取波区的 $1/R$ 项，有

$$
\mathbf H'=ik'\hat{\mathbf R}\times\mathbf A',
\qquad \mathbf E'=\mathbf H'\times\hat{\mathbf R}.
$$

第二式给出电、磁场的相对方向以及 $|\mathbf E'|=|\mathbf H'|$。由于真空波数为 $\omega/c$，在同一距离和方向上，略去共同相位后得到

$$
\mathbf H=n\mathbf H_0,\qquad
\mathbf E=\sqrt{\frac{\mu}{\varepsilon}}\,n\mathbf E_0
=\mu\mathbf E_0.
$$

时间平均波印廷矢量为 $\langle\mathbf S\rangle=(c/8\pi)\operatorname{Re}(\mathbf E\times\mathbf H^*)$。每个方向的径向通量都乘以同一因子，故对总辐射功率也有

$$
\boxed{\displaystyle \frac{I}{I_0}=\mu n
=\mu^{3/2}\varepsilon^{1/2}}.
$$

### 题面中“偶极”的含义

上述结果对应给定外加电流的电偶极项。若题面也涵盖固定磁偶极矩 $\mathbf m$ 的局域电流源，则该源可写成 $\mathbf j_{\rm ex}=c\nabla\times[\mathbf m\,\delta(\mathbf r)]$。此时 $\int\mathbf j_{\rm ex}\,dV=0$，波区积分的首项为 $ic k'\hat{\mathbf R}\times\mathbf m$，比电偶极情形多一个波数因子。在同一频率和固定 $\mathbf m$ 下，场幅之比各多一个 $n$，因此磁偶极的强度比为

$$
\boxed{\displaystyle \frac{I_{\rm m}}{I_{{\rm m},0}}
=\mu n^3=\mu^{5/2}\varepsilon^{3/2}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By substituting $\mathbf{E} = \sqrt{(\mu / \varepsilon) E^{\prime}}$ , $\mathbf{H} = \mathbf{H}^{\prime}$ , $c = \omega^{\prime} / \sqrt{(\varepsilon \mu)}$ , equations (89.1) are brought to the form $\operatorname{curl} \mathbf{E}^{\prime} = i \omega^{\prime} \mathbf{H}^{\prime} / c$ , $\operatorname{curl} \mathbf{H}^{\prime} = -i \omega^{\prime} \mathbf{E}^{\prime} / c + 4 \pi \mathrm{j}_{\mathrm{ex}} / c$ , which do not involve $\varepsilon$ or $\mu$ . The solution of these equations for dipole emission gives a vector field potential in the wave region (see Fields, §67) $\mathbf{A}^{\prime} = (1 / c R_0)\int_{\mathbf{j}_{\mathrm{ex}}} dV$ , where $R_0$ is the distance from the source; the phase factors are omitted, since they do not affect the calculation of the intensity. Hence we see that, for given $j_{ex}$ , we can put $A' = A_{0}$ , where the suffix 0 signifies the value for the source field in a vacuum. The values of $H'$ and $E'$ are

<!-- Source PDF p. 324 -->

$$
\mathbf {H} ^ {\prime} = i \mathbf {k} ^ {\prime} \times \mathbf {A} ^ {\prime} = i \sqrt {(\varepsilon \mu)} \mathbf {k} \times \mathbf {A} _ {0} = \sqrt {(\varepsilon \mu)} \mathbf {H} _ {0}, \qquad \mathbf {E} ^ {\prime} = \mathbf {H} ^ {\prime}.
$$

Hence $\mathbf{H}=\sqrt{(\varepsilon\mu)\mathbf{H}_{0}}$ , $E=\mu E_{0}$ and $I=I_{0}\mu^{3/2}\varepsilon^{1/2}$ . This is the required solution.

---
