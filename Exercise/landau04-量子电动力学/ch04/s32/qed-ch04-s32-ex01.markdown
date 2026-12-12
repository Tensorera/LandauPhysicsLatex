## 题面

> [中文第 4 卷 · §32 · 第 1 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s32-problems.tex) / [英文第 4 卷 · §32 · 第 1 题 · 原书 PDF 第 135 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s32-problems.tex)

求电子在均匀恒定磁场中的能级。采用自然单位 $c=\hbar=1$，磁场沿 $z$ 轴，记为 $\mathbf H=H\mathbf e_z$，其中 $H>0$。

## 解答

### 解题思路

选取保留 $y,z$ 平移对称性的矢量势，把这两个方向的正则动量固定。对定态狄拉克方程平方后，剩下的 $x$ 向方程是一个谐振子，加上由动量对易关系产生的自旋项。

### 平方狄拉克哈密顿量

记电子带符号的电荷为 $e=-|e|$。选取 $\mathbf A=(0,Hx,0)$、标势为零，定义动量 $\boldsymbol\pi=\mathbf p-e\mathbf A$，其中 $\mathbf p=-\mathrm i\boldsymbol\nabla$。狄拉克哈密顿量为

$$
\mathcal H_D=\boldsymbol\alpha\cdot\boldsymbol\pi+\beta m.
$$

由于 $\{\alpha_i,\beta\}=0$，质量项与动量项的交叉项消失。用 $\alpha_i\alpha_j=\delta_{ij}I+\mathrm i\epsilon_{ijk}\Sigma_k$ 和 $[\pi_x,\pi_y]=\mathrm i eH$，得到

$$
(\boldsymbol\alpha\cdot\boldsymbol\pi)^2
=\boldsymbol\pi^2+\mathrm i\Sigma_z[\pi_x,\pi_y]
=\boldsymbol\pi^2-eH\Sigma_z,\qquad
\mathcal H_D^2=m^2+\boldsymbol\pi^2-eH\Sigma_z.
$$

$\mathcal H_D^2$ 与 $p_y,p_z,\Sigma_z$ 对易。取辅助函数 $\varphi$ 具有因子 $\exp[\mathrm i(p_y y+p_z z)]$，并满足 $\Sigma_z\varphi=\sigma\varphi$，其中 $\sigma=\pm1$。其 $x$ 向方程为

$$
\left[-\frac{\mathrm d^2}{\mathrm dx^2}
+(p_y-eHx)^2-eH\sigma\right]\varphi
=(\varepsilon^2-m^2-p_z^2)\varphi.
$$

### 谐振子量子化与能级简并

令 $x_0=p_y/(eH)$，再令 $u=\sqrt{|e|H}\,(x-x_0)$。前两个算符项变为

$$
|e|H\left(-\frac{\mathrm d^2}{\mathrm du^2}+u^2\right).
$$

括号内算符等于 $2a^\dagger a+1$，其中 $a=(u+\mathrm d/\mathrm du)/\sqrt2$。平方可积的本征函数对应 $n=0,1,2,\ldots$，所以

$$
\boxed{
\varepsilon^2=m^2+p_z^2+|e|H(2n+1)-eH\sigma.
}
$$

电子的物理能级取正能量支。因为 $e=-|e|$，写成朗道能级指标 $N=n+(1+\sigma)/2$ 时，

$$
\boxed{\varepsilon_N(p_z)=\sqrt{m^2+p_z^2+2|e|HN},
\qquad N=0,1,2,\ldots .}
$$

最低能级只有 $(n,\sigma)=(0,-1)$ 这一种组合。对每个 $N\ge1$，$(N,-1)$ 和 $(N-1,+1)$ 给出同一能量。$p_y$ 决定振子中心 $x_0$，所以改变 $p_y$ 会改变轨道中心而保持能量。

### 核对一阶方程与自旋标记

在标准表象中，将定态波函数写成两个二分量旋量 $(u_D,v_D)^{\mathsf T}$。正能量支的一阶方程给出

$$
v_D=\frac{\boldsymbol\sigma\cdot\boldsymbol\pi}{\varepsilon+m}\,u_D.
$$

将它代回上分量方程，恰好得到同一个振子方程。这也说明，平方方程给出的正能级可以恢复为原狄拉克方程的解。由于 $\sigma_x\pi_x+\sigma_y\pi_y$ 一般会翻转自旋，上下两部分一般含有不同的 $\Sigma_z$ 分量。这里的 $\sigma$ 是辅助平方方程的标记。最低朗道能级是一个特例，其横向降算符湮灭振子基态，对应的完整正能波函数可以取为 $\Sigma_z=-1$ 的本征态。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The vector potential is $A_{x} = A_{z} = 0$ , $A_{y} = Hx$ (the field $H$ being along the $z$ -axis). The components $p_y, p_z$ of the generalized momentum (as well as the energy) are conserved.

We use the second-order equation for the auxiliary function $\phi$ (see (32.8)), and assume that $\phi$ is an eigenfunction of the operator $\Sigma_z$ (with eigenvalue $\sigma = \pm 1$ ) and of the operators $\hat{p}_y, \hat{p}_z$ . The equation for $\phi$ is

$$
\left\{- \frac {d ^ {2}}{d x ^ {2}} + (e H x - p _ {y}) ^ {2} - e H \sigma \right\} \phi = (\varepsilon^ {2} - m ^ {2} - p _ {z} ^ {2}) \phi .
$$

This equation is the same in form as Schrödinger's equation for a linear oscillator. The eigenvalues of $\varepsilon$ are given by

$$
\varepsilon^ {2} - m ^ {2} - p _ {z} ^ {2} = | e | H (2 n + 1) - e H \sigma , \quad n = 0, 1, 2, \dots ;
$$

cf. QM, §112. The wave function $\psi$ , which is to be determined from $\phi$ according to (32.8), is not an eigenfunction of the operator $\Sigma_z$ , in accordance with the fact that the spin is not conserved for a particle in motion.

---
