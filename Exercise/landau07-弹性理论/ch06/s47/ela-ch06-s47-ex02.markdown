## 题面

> [中文第 7 卷 · §47 · 第 2 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s47-problems.tex)

考虑耗散，求第二声学支沿层面传播时的色散关系，即波矢与层法线的夹角为 $\theta=\pi/2$ 时的色散关系。第二声学支是一般斜向传播时相速度较小的一支，其长波相速度在这一方向上趋于零。

## 解答

### 解题思路

波矢在层面内时，第二支的速度极化沿层法线。此时层位移产生弯曲回复力，法向速度的横向梯度产生黏性力。先把这两个力写入动量方程，再检验慢模中能否忽略惯性和逾渗。

### 法向动量方程与层位移方程

取 $z$ 轴沿层法线，$x$ 轴沿波矢，令 $v=v_z$、$u$ 为法向层位移，取平面波因子 $\exp(\mathrm ikx-\mathrm i\omega t)$。这个极化满足 $\nabla\cdot\boldsymbol v=0$。弯曲能密度为 $\tfrac12K_1(\partial_x^2u)^2$，对应的回复力密度为 $-K_1\partial_x^4u$。按题中的黏度约定，剪切应力为

$$
\sigma'_{zx}=\frac{\eta_3}{2}\partial_xv,
\qquad
\partial_x\sigma'_{zx}=-\frac{\eta_3}{2}k^2v.
$$

令 $\eta_{\mathrm{eff}}=\eta_3/2$。法向动量方程为

$$
-\mathrm i\omega\rho v=-K_1k^4u-\eta_{\mathrm{eff}}k^2v.
$$

以 $\lambda_p$ 表示逾渗系数，即层相对流体的速度等于 $\lambda_p$ 乘以作用在层上的回复力密度。于是

$$
-\mathrm i\omega u=v-\lambda_pK_1k^4u.
$$

若忽略逾渗，运动学关系是 $v=\partial_tu=-\mathrm i\omega u$。所给材料写成了 $v=\mathrm i\omega u$，与题中采用的时间因子 $\exp(-\mathrm i\omega t)$ 符号相反。

### 取长波慢模极限

记衰减率 $s=\mathrm i\omega$，消去 $v$ 可得保留惯性和逾渗时的色散方程

$$
\left(\frac{\eta_{\mathrm{eff}}}{\rho}k^2-s\right)
\left(\lambda_pK_1k^4-s\right)+\frac{K_1}{\rho}k^4=0.
$$

长波时，逾渗贡献为 $O(k^4)$。忽略这一项后，慢根和快根由同一个二次方程给出，慢根为

$$
s_{\mathrm{slow}}
=\frac{\eta_{\mathrm{eff}}k^2}{2\rho}
\left(1-\sqrt{1-\frac{4\rho K_1}{\eta_{\mathrm{eff}}^2}}\right).
$$

在题解采用的 $\rho K_1/\eta_{\mathrm{eff}}^2\ll1$ 的条件下，展开根号，得到第二声学支的长波色散关系

$$
\boxed{\mathrm i\omega\simeq\frac{K_1}{\eta_{\mathrm{eff}}}k^2
=\frac{2K_1}{\eta_3}k^2.}
$$

用这个结果回代，惯性项与黏性项之比约为 $\rho K_1/\eta_{\mathrm{eff}}^2$，而逾渗贡献与慢模衰减率之比约为 $\lambda_p\eta_{\mathrm{eff}}k^2$，分别验证了小惯性和长波近似。$K_1/\eta_{\mathrm{eff}}$ 的量纲是扩散系数，且为正，所以该模态随时间衰减。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 在题设条件下波速 v 的方向沿 z 轴, 而所有物理量均依赖于 x. 把方程 (46.13) 投影到 z 轴, 我们得到

$$
- \mathrm{i} \omega \rho v = - K _ {1} k ^ {4} u + \mathrm{i} k \sigma_ {z x} ^ {\prime}.\tag{2}
$$

借助于方程(41.7)求得

$$
\sigma_ {z x} ^ {\prime} = \frac {\mathrm{i} k \eta_ {3}}{2} v.
$$

容易确认,由于参量 $K_{1}\rho/\eta_{3}^{2}$ 很小(与式(42.7)比较),方程(2)的左端可忽略,而在k很小的情况下逾渗效应不重要,因此有 $v=i\omega u$ .最终我们得到色散关系:

$$
\mathrm{i} \omega = \frac {2 K _ {1}}{\eta_ {3}} k ^ {2}.
$$

---
