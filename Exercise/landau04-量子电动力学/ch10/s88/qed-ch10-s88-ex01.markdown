## 题面

> [中文第 4 卷 · §88 · 第 1 题 · 原书 PDF 第 384 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s88-problems.tex) / [英文第 4 卷 · §88 · 第 1 题 · 原书 PDF 第 385 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s88-problems.tex)

求两个光子碰撞生成电子–正电子对的总截面，即 $\gamma+\gamma\to e^-+e^+$ 的截面（G. Breit、J. A. Wheeler，1934）。入射光子取非极化，末态自旋求和。采用 $c=\hbar=1$，记电子质量为 $m$，经典电子半径为 $r_e=e^2/m$。

## 解答

### 解题思路

把光生电子对看成双光子湮没的逆过程。两过程共用自旋求和后的平方振幅，但入射通量、末态相空间和全同粒子计数不同。先求出逆过程与湮没过程的截面关系，再对共享的角分布积分。

### 逆过程的通量与粒子计数

记光子四动量为 $k_1,k_2$，取
$$
t=(k_1+k_2)^2=2k_1\cdot k_2,\qquad
v=\sqrt{1-\frac{4m^2}{t}}.
$$
在质心系，两光子的能量各为 $\omega=\sqrt t/2$，电子和正电子的能量也各为 $\omega$。它们的动量大小为 $\omega v$，所以 $v$ 是任一出射带电粒子的速度。成对生成的阈值是 $t=4m^2$。

令 $\mathrm d\sigma_{\rm ann}^{\rm ord}$ 表示按两个末态光子都带标签计算的湮没微分截面。初态平均时，每个光子有两个偏振，每个带电粒子有两个自旋态，故正、逆过程的初态平均因子相同。两体截面的运动学因子是 $p_{\rm out}/p_{\rm in}$。对生成过程，此因子为 $v$；对湮没过程，则为 $1/v$。因此在对应的质心系角元上，
$$
\mathrm d\sigma_{\rm form}=v^2\,\mathrm d\sigma_{\rm ann}^{\rm ord}.
$$
把带标签的湮没微分截面积遍整个立体角时，每个双光子末态被数两次，故 $\sigma_{\rm ann}=\tfrac12\int\mathrm d\sigma_{\rm ann}^{\rm ord}$。生成过程的末态可用电子方向唯一标记，积分后得到
$$
\sigma_{\rm form}=2v^2\sigma_{\rm ann}.
$$

### 平方振幅的角积分

设 $p$ 为出射电子的四动量，$z=\cos\theta$，其中 $\theta$ 是电子方向与光子 $k_1$ 在质心系中的夹角。令 $a=p\cdot k_1$、$b=p\cdot k_2$、$g^2=4\pi e^2$。两个图对应两种光子顶点顺序，内部电子线的分母分别为 $(p-k_1)^2-m^2=-2a$ 和 $(p-k_2)^2-m^2=-2b$。对末态用电子和正电子的自旋完备关系，对初态用偏振求和并取平均，两个图的平方及干涉合为
$$
\overline{|\mathcal M|^2}
=2g^4\left[
\frac ab+\frac ba
+2m^2\left(\frac1a+\frac1b\right)
-m^4\left(\frac1a+\frac1b\right)^2
\right].
$$
在质心系，$a=t(1-vz)/4$、$b=t(1+vz)/4$。设 $D=1-v^2z^2$，利用 $4m^2/t=1-v^2$，上式方括号变为
$$
-2+\frac{4(2-v^2)}{D}-\frac{4(1-v^2)^2}{D^2}.
$$
记 $L=\ln[(1+v)/(1-v)]$。积分时用到
$$
\int_{-1}^1\frac{\mathrm dz}{D}=\frac{L}{v},\qquad
\int_{-1}^1\frac{\mathrm dz}{D^2}=\frac1{1-v^2}+\frac{L}{2v}.
$$
所以方括号的积分为 $2(3-v^4)L/v-4(2-v^2)$。代入 $\mathrm d\sigma_{\rm form}/\mathrm dz=v\overline{|\mathcal M|^2}/(32\pi t)$，得
$$
\boxed{
\sigma_{\rm form}=\frac{\pi r_e^2}{2}(1-v^2)
\left[
(3-v^4)\ln\frac{1+v}{1-v}-2v(2-v^2)
\right].}
$$
在阈值附近 $L=2v+O(v^3)$，所以 $\sigma_{\rm form}\simeq\pi r_e^2v$，与末态两体相空间随 $v$ 缩小一致。

### 用任意迎头碰撞系的光子能量表示

若两光子在某参考系中反向运动，能量分别为 $\omega_1,\omega_2$，则 $k_1\cdot k_2=2\omega_1\omega_2$，故 $t=4\omega_1\omega_2$。总截面仍由上式给出，其中代入
$$
\boxed{v=\sqrt{1-\frac{m^2}{\omega_1\omega_2}}.}
$$
这里的 $v$ 仍是由不变量确定的质心系速度。成对生成要求 $\omega_1\omega_2\ge m^2$，等号处截面为零。若两光子夹角为 $\phi$，相应的不变量为 $t=2\omega_1\omega_2(1-\cos\phi)$，可直接用它计算同一个 $v$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This is the process inverse to the two-photon annihilation of an electron pair. The squared amplitudes are the same for the two processes, and their relationship to the cross-section differs only in that here $I^{2} = (k_{1}k_{2})^{2} = \frac{1}{4}t^{2}$ . Hence

$$
d \sigma_ {\text { form }} = d \sigma_ {\text { ann }} \frac {t - 4 m ^ {2}}{t}.
$$

In the centre-of-mass system $(t = 4\varepsilon^2 = 4\omega^2)$ ,

$$
d \sigma_ {\text { form }} = v ^ {2} d \sigma_ {\text { ann }},
$$

where v is the velocity of the components of the pair. In integrating to obtain the total cross-section, the result is not to be divided by 2 (as in the case of annihilation), because the two final particles (electron and positron) are not identical. Hence, in the centre-of-mass system,

$$
\begin{array}{r l} \sigma_ {\text { form }} & = 2 v ^ {2} \sigma_ {\text { ann }} \\ & = \frac {1}{2} \pi r _ {e} ^ {2} (1 - v ^ {2}) \left\{(3 - v ^ {4}) \log \frac {1 + v}{1 - v} - 2 v (2 - v ^ {2}) \right\}. \end{array}\tag{1}
$$

In an arbitrary frame of reference K, in which the two photons $k_{1}$ and $k_{2}$ are moving in opposite directions, we have (from the invariance of $k_{1}k_{2}$ )

$$
\omega_ {1} \omega_ {2} = \omega^ {2},
$$

where $\omega$ is the energy of the photons in the centre-of-mass system. Since this energy is equal to that of the pair components, we have $\omega = \varepsilon = m/\sqrt{(1 - v^{2})}$ . To change to the frame K, we must therefore put in (1)

$$
\boldsymbol {v} = \sqrt {(1 - m ^ {2} / \omega_ {1} \omega_ {2})}.
$$

---
