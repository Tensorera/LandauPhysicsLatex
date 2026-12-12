## 题面

> [中文第 7 卷 · §47 · 第 3 题 · 原书 PDF 第 223 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s47-problems.tex)

考虑耗散，求第二声学支垂直于层面传播时的色散关系，即波矢与层法线的夹角为 $\theta=0$ 时的色散关系。第二声学支的长波相速度在这一方向上趋于零。

## 解答

### 解题思路

沿层法线传播的慢模可在不可压缩近似下处理，此时质量守恒约束了法向流速。先用这一约束确定液晶层如何运动，再由层间伸缩的回复力求逾渗弛豫率。

### 法向层位移的逾渗弛豫

取波矢 $\boldsymbol k=k\hat{\boldsymbol z}$，其中 $k\ne0$。在第二支的低频近似中，$\nabla\cdot\boldsymbol v=0$ 给出 $\mathrm ikv_z=0$，所以 $v_z=0$。横向速度与这个只依赖 $z$ 的层位移解耦，可在求该模态时取为零。液晶层只能通过相对流体的逾渗改变位置。

令 $u(z,t)$ 为法向层位移，$\rho$ 为平衡质量密度，$B$ 为题中按单位质量归一化的层间伸缩模量，故 $\rho B$ 具有压强量纲。暂取等温条件，伸缩能和对应的回复力密度为

$$
F_{\mathrm{el}}=\frac{\rho B}{2}(\partial_z u)^2,
\qquad
f_u=-\frac{\delta}{\delta u}\int F_{\mathrm{el}}\,\mathrm d^3r
=\rho B\,\partial_z^2u.
$$

以 $\lambda_p$ 表示逾渗系数。利用 $\partial_t u-v_z=\lambda_p f_u$ 和 $v_z=0$，得到

$$
\partial_t u=\lambda_p\rho B\,\partial_z^2u.
$$

代入 $u\propto\exp(\mathrm ikz-\mathrm i\omega t)$，即得

$$
\boxed{\mathrm i\omega=\lambda_p\rho B\,k^2.}
$$

对于 $\lambda_p>0$、$B>0$，这是一个衰减的扩散模态，扩散系数为 $\lambda_p\rho B$。

### 等温近似的适用条件

沿层法线的温度扰动以约 $\chi_\parallel k^2$ 的速率弛豫，其中 $\chi_\parallel$ 是沿层法线的热扩散系数。当 $\chi_\parallel\gg\lambda_p\rho B$ 时，温度在层位移显著变化之前便已趋于均匀，可以在逾渗方程中略去温度梯度项。此时上式中的 $B$ 应取等温模量。若两种弛豫速率相近，则须联立温度和层位移方程，衰减率还取决于两者的热弹性耦合。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 在此情况下, 不可压缩条件导致 v=0, 于是层状相液晶的运动只能通过逾渗一个途径发生. 此时由式(46.5)和(46.14), 我们有

$$
\frac {\partial u}{\partial t} = \lambda_ {p} \rho B \frac {\partial^ {2} u}{\partial z ^ {2}},
$$

或

$$
\mathrm{i} \omega = \lambda_ {p} \rho B k ^ {2},
$$

在式(46.14)中,我们舍弃了带温度梯度的项.如果温度比位移弛豫得快,亦即如果 $\chi_{//}\gg\lambda_{p}\rho B$ ,这样做是可以的.在这一情况下,应当把B理解为等温弹性模量.

---
