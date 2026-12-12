## 题面

> [中文第 4 卷 · §81 · 第 7 题 · 原书 PDF 第 344 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 7 题 · 原书 PDF 第 343 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

在极端相对论情形下，电子和 $\mu$ 子在质心系中的能量分别满足 $\varepsilon_e\gg m$ 和 $\varepsilon_\mu\gg\mu$。两粒子各处于确定的螺旋度态。求入射自旋平行与反平行时，电子和 $\mu$ 子弹性散射的微分截面之比。这里 $m$ 和 $\mu$ 分别为电子和 $\mu$ 子的质量，采用 $c=\hbar=1$。

可沿用习题 4 按初态螺旋度计算截面的方法。题附注指出，§144 末尾还给出了另一种解法。

## 解答

### 解题思路

先把质心系中的自旋方向换成螺旋度标记。电子和 $\mu$ 子是可区分的粒子，最低阶只有单光子交换，因此算出两种螺旋度组合的电流收缩，就能直接取截面之比。

### 单光子交换的螺旋度振幅

记过程为 $e^-(p_1)+\mu^-(p_2)\to e^-(p_3)+\mu^-(p_4)$，取度规号差为 $(+---)$，并定义
$$
s=(p_1+p_2)^2,\qquad t=(p_1-p_3)^2,\qquad u=(p_1-p_4)^2.
$$
以 $h_i=2\lambda_i=\pm1$ 表示入射粒子的螺旋度，$g$ 表示归一化后的光子顶点耦合常数。略去质量后，矢量电流沿每条费米子线保持螺旋度。单光子交换振幅为
$$
\mathcal M=\frac{g^2}{t}
\bigl[\bar u(p_3)\gamma^\nu u(p_1)\bigr]
\bigl[\bar u(p_4)\gamma_\nu u(p_2)\bigr].
$$

对末态自旋求和，对初态使用投影 $u_h(p)\bar u_h(p)=(1+h\gamma^5)\not p/2$，其中 $\not p=\gamma^\nu p_\nu$。两条线的迹各有对称部分和正比于 $h_i$ 的反对称部分。对称部分的收缩给出 $s^2+u^2$，反对称部分的收缩给出 $h_1h_2(s^2-u^2)$。具体地，令 $A=(p_1\cdot p_2)(p_3\cdot p_4)=s^2/4$，$B=(p_1\cdot p_4)(p_2\cdot p_3)=u^2/4$，两项分别是 $8(A+B)$ 和 $8h_1h_2(A-B)$。于是
$$
|\mathcal M_{h_1h_2}|^2
=\frac{2g^4}{t^2}
\left[s^2+u^2+h_1h_2(s^2-u^2)\right].
$$
相同螺旋度对应 $4g^4s^2/t^2$，相反螺旋度对应 $4g^4u^2/t^2$。

### 换成质心系散射角

两入射动量方向相反，所以自旋平行对应 $h_1h_2=-1$，自旋反平行对应 $h_1h_2=+1$。两种初态的通量与末态相空间相同，故截面比为 $u^2/s^2$。若 $\theta$ 是质心系中电子的散射角，$p$ 是该系中入射动量的大小，则极端相对论近似给出
$$
s\simeq 4p^2,\qquad u\simeq-2p^2(1+\cos\theta).
$$
因此
$$
\boxed{\frac{\mathrm d\sigma_{\uparrow\uparrow}}
{\mathrm d\sigma_{\uparrow\downarrow}}
=\left(\frac{1+\cos\theta}{2}\right)^2
=\cos^4\frac{\theta}{2}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION.† As in Problem 4, we find

$$
d \sigma \uparrow \uparrow / d \sigma \uparrow \downarrow = \cos^ {4} \frac {1}{2} \theta .
$$

where $\theta$ is the scattering angle in the centre-of-mass system.

---
