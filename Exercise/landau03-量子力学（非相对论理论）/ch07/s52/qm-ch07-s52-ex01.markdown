## 题面

> [中文第 3 卷 · §52 · 第 1 题 · 原书 PDF 第 191 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s52-problems.tex) / [英文第 3 卷 · §52 · 第 1 题 · 原书 PDF 第 207 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s52-problems.tex)

采用只精确到指数因子的准经典近似，求氘核与重核碰撞时氘核解体为质子和中子的概率。把重核视为产生库仑场的固定力心。（E. M. Lifshitz，1939）

## 解答

### 解题思路

在给出主要指数贡献的对头碰撞中，先用能量守恒和动量匹配确定复跃迁点，再将氘核入射段与质子、中子出射段的作用量接起来。对所有末态能量求和时，作用量虚部最小的能量分配决定总概率的指数。

### 确定复跃迁点

在本题的准经典近似中，取起主要作用的零轨道角动量通道，运动化为沿碰撞轴的一维运动。记氘核结合能为 $\epsilon$，核子质量为 $m$，取氘核质量为 $2m$。用 $\epsilon$ 作能量单位、$\sqrt{\epsilon/m}$ 作速度单位，定义
$$
q=\frac{\epsilon r}{Ze^2},\qquad
C=Ze^2\sqrt{\frac m\epsilon}.
$$
这里 $Ze^2/r$ 是氘核或质子与重核之间的库仑势能，$C$ 具有作用量量纲。记 $E$ 为入射氘核的无量纲动能，$E_n,E_p$ 为出射中子和质子在无穷远处的无量纲动能。两粒子均能逃逸的通道要求 $E>1$，且
$$
E_p+E_n=E-1,\qquad 0\le E_n\le E-1.
$$

设 $q_0$ 为复跃迁点，$v_d,v_p$ 为该点处的氘核和质子速度，$s=v_n$ 为中子的有号速度。能量关系和跃迁点的动量匹配条件为
$$
E_n=\frac{s^2}{2},\qquad
E_p=\frac{v_p^2}{2}+\frac{1}{q_0},\qquad
E=v_d^2+\frac{1}{q_0},\qquad
v_p+s=2v_d.
$$
消去 $E_p,E_n$ 和 $v_d$，得到
$$
\frac{v_p^2+s^2}{2}-\frac{(v_p+s)^2}{4}
=\frac{(v_p-s)^2}{4}=-1.
$$
取给出衰减指数的分支，
$$
v_p=s+2i,\qquad v_d=s+i,\qquad
\boxed{q_0^{-1}=E+1-s^2-2is}.
$$
英文 OCR 在 $q_0^{-1}$ 中给出的虚项符号与这组速度不一致。直接代入 $q_0^{-1}=E-v_d^2$ 即得到上式。反转速度中的虚部时，$q_0^{-1}$ 也须随之共轭。

### 求给定末态能量的作用量

在能量固定的准经典描述中，各段用约化作用量 $\int p\,\mathrm dr$。无穷远处的实轴运动只贡献实部，所求虚部可用下列原函数在跃迁点处的值表示。设某一带电粒子的质量为 $\mu m$，无量纲能量为 $K$，则
$$
J_{\mu,K}(q)
=q\sqrt{2\mu(K-1/q)}
-\sqrt{\frac{2\mu}{K}}\,
\operatorname{arcosh}\sqrt{Kq},
\qquad
\frac{\mathrm dJ_{\mu,K}}{\mathrm dq}=\sqrt{2\mu(K-1/q)}.
$$
取 $J_{\mu,K}$ 在实转向点 $q=1/K$ 为零。氘核段以 $q_0$ 为终点，质子段以 $q_0$ 为起点，中子段的动量恒为 $\sqrt{m\epsilon}\,s$。因此总作用量 $S$ 的虚部为
$$
\operatorname{Im}S
=C\,\operatorname{Im}
\left[J_{2,E}(q_0)-J_{1,E_p}(q_0)-s q_0\right].
$$
跃迁点处三个动量乘坐标的项合为 $q_0(2v_d-v_p-s)=0$。于是令 $F=\operatorname{Im}S/C$，有
$$
\begin{aligned}
F(E_n)&=\operatorname{Im}\left[
\sqrt{\frac{2}{E_p}}\,\operatorname{arcosh}\sqrt{E_pq_0}
-\frac{2}{\sqrt E}\,\operatorname{arcosh}\sqrt{Eq_0}\right],\\
w(E_n)&\sim\exp\left[-\frac{2C}{\hbar}F(E_n)\right].
\end{aligned}
$$
两个反双曲余弦要沿各自的动量分支延拓。在 $s=0$ 时，$q_0$ 位于两个带电粒子的转向点之内，取 $\operatorname{arcosh}\sqrt{Kq_0}=i\arccos\sqrt{Kq_0}$，并从这里连续延拓到非零 $s$。因两种中子运动方向对应 $s$ 的相反符号，并有 $q_0(-s)=q_0(s)^*$、$v_{p,d}(-s)=-v_{p,d}(s)^*$，作用量虚部相同。以下取 $s\ge 0$。概率指数中的因子 $2$ 来自对跃迁振幅取模平方。

### 找到总概率的主导能量分配

令 $P=E_p=E-1-s^2/2$，并记 $\Theta=\operatorname{Im}\operatorname{arcosh}\sqrt{Pq_0}$。求 $F$ 对 $s$ 的导数时，由 $2v_d-v_p-s=0$，所有含 $\mathrm dq_0/\mathrm ds$ 的项在跃迁点相消。用 $\mathrm dP/\mathrm ds=-s$ 得
$$
\frac{\mathrm dF}{\mathrm ds}
=\operatorname{Im}\left[-q_0+s\frac{\partial J_{1,P}(q_0)}{\partial P}\right],
\qquad
\frac{\partial J_{1,P}(q_0)}{\partial P}
=\frac{q_0 v_p}{2P}+\frac{\operatorname{arcosh}\sqrt{Pq_0}}{\sqrt{2P^3}}.
$$
由 $E_n=s^2/2$ 和 $q_0^{-1}=E+1-s^2-2is$，可整理为
$$
\frac{\mathrm dF}{\mathrm dE_n}
=\frac{P-2-s^2/2}{P\,\mathcal D}
+\frac{\Theta}{\sqrt{2P^3}},
\qquad
\mathcal D=(E+1-s^2)^2+4s^2.
$$
为判断符号，令 $t=\sqrt{2P}$。由 $\tanh(\operatorname{arcosh}\sqrt{Pq_0})=v_p/t$，得
$$
2\Theta=\arg\bigl[(t+s+2i)(t-s+2i)\bigr]
=\arg\bigl[t^2-s^2-4+4it\bigr],
\qquad 0<2\Theta<\pi.
$$
这个复数的模为 $2\sqrt{\mathcal D}$，故
$$
\sin(2\Theta)=\frac{t}{\sqrt{\mathcal D}},\qquad
\cos(2\Theta)=\frac{P-2-s^2/2}{\sqrt{\mathcal D}}.
$$
代回导数，
$$
\frac{\mathrm dF}{\mathrm dE_n}
=\frac{\Theta-\tfrac14\sin(4\Theta)}{\sqrt{2P^3}}>0.
$$
因此对自由出射通道求和时，最小作用量虚部出现在 $E_n\to0^+$。此时 $P=E-1$，$q_0=1/(E+1)$，得到总概率的指数
$$
\boxed{
w_{\mathrm{tot}}\sim
\exp\left\{-\frac{2Ze^2}{\hbar}\sqrt{\frac m\epsilon}
\left[
\sqrt{\frac{2}{E-1}}\arccos\sqrt{\frac{E-1}{E+1}}
-\frac{2}{\sqrt E}\arccos\sqrt{\frac E{E+1}}
\right]\right\}.
}
$$
在这个端点，质子的禁区作用量与氘核的禁区作用量从同一 $q_0$ 算起。两者重叠的区间内，质子的禁区动量模更大，且质子的转向点 $1/(E-1)$ 更远，因此方括号为正。指数近似要求 $2CF(0)/\hbar\gg1$。

### 给出低中子能量处的谱形

由上面的导数，在自由出射一侧有 $F(E_n)=F(0)+bE_n+O(E_n^2)$，其中
$$
b=\frac{3-E}{(E-1)(E+1)^2}
+\frac{1}{\sqrt{2(E-1)^3}}\arccos\sqrt{\frac{E-1}{E+1}}.
$$
所以在指数精度下，靠近端点的谱形为
$$
\frac{\mathrm dw}{\mathrm dE_n}
\sim
\exp\left[-\frac{2C}{\hbar}F(0)\right]
\exp\left[-\frac{2C}{\hbar}bE_n\right].
$$
若只写随 $E_n$ 变化的部分，可以省去第一个指数因子。第二项系数中的 $(E-1)^{3/2}$ 来自对 $\sqrt{2/P}$ 求导，英文 OCR 中的平方幂与此不一致。原注还指出，将 $E_n<0$ 解释为中子被重核俘获时，$E_n=0$ 是两侧作用量虚部均上升的尖点。上式是自由出射通道在 $E_n=0$ 的右侧展开。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The principal contribution to the reaction probability comes from collisions with zero orbital angular momentum. In the quasi-classical approximation these are the head-on collisions, in which the movement of the particles becomes one-dimensional.

Let $E$ be the deuteron energy in units of $\epsilon$ , the binding energy of the proton and the neutron in the deuteron; $E_n$ and $E_p$ the energies of the released neutron and proton in the same units. We shall also use the dimensionless coordinate $q = \varepsilon r!Ze^2$ (where $Ze$ is the charge on the nucleus), and denote by $q_0$ its value (which is in general complex) at the "transition point", i.e. at the "moment of disintegration" of the deuteron. We can write

$$
E _ {n} = \frac {1}{2} v _ {n} ^ {2}, \quad E _ {\mu} = \frac {1}{2} v _ {\mu} ^ {2} + \frac {1}{q _ {0}}, \quad E = v _ {d} ^ {2} + \frac {1}{q _ {0}};\tag{1}
$$

here $v_n, v_p$ and $v_d$ are the velocities of the particles at the moment of disintegration, in units of $\nu (\epsilon / m)$ , where $m$ is the nucleon mass; $v_n$ is real and is the same as the velocity of the released neutron, but $v_p$ and $v_d$ are complex. The conditions for the conservation of energy and momentum at the transition point give

$$
\beta^ {*} x ^ {*} = - i \exp \left[ \frac {2 i}{\hbar} \left(\int p d t + p _ {1} x _ {1}\right)\right], \quad x _ {1} \rightarrow - \infty .
$$

$$
E _ {p} + E _ {n} = E - 1, \quad v _ {p} + v _ {n} = 2 v _ {d},\tag{2}
$$

whence

$$
v _ {p} = 2 i + v _ {n}, \quad v _ {d} = i + v _ {n}, \quad \frac {1}{q _ {0}} = E + 1 - v _ {n} ^ {2} + 2 i v _ {n}.
$$

The action of the system before the transition corresponds to the motion of the deuteron in the field of the nucleus up to the point of disintegration; its imaginary part is

$$
\begin{array}{r l} \operatorname{im} S _ {1} & = Z e ^ {2} \sqrt {\frac {m}{\epsilon}} \operatorname{im} \int_ {w} ^ {q} \sqrt {\left[ 4 (E - \frac {1}{q}) \right]} \mathrm{d} q \\ & = Z e ^ {2} \sqrt {\frac {m}{\epsilon}} \operatorname{im} \left\{2 q _ {0} v _ {d} - \frac {2}{\sqrt {E}} \cosh^ {- 1} (\varphi_ {0} E) \right\}. \end{array}\tag{3}
$$

After the transition, the action corresponds to the motion of the neutron and the proton away from the point of disintegration:

$$
\begin{array}{r l} \mathrm{im} S _ {2} = & Z e ^ {2} \sqrt {\frac {m}{\epsilon}} \mathrm{im} \left\{\int_ {q _ {*}} ^ {\infty} v _ {n} \mathrm{d} q + \int_ {q _ {*}} ^ {\infty} \sqrt {\left[ 2 (E _ {p} - \frac {1}{q}) \right]} \mathrm{d} q \right\} \\ = & Z e ^ {2} \sqrt {\frac {m}{\epsilon}} \mathrm{im} \left\{- \tau_ {n} q _ {0} - \tau_ {p} q _ {0} + \sqrt {\frac {2}{E _ {p}}} \cosh^ {- 1} \sqrt {(q _ {0} E _ {p})} \right\}. \end{array}\tag{4}
$$

According to (52.1), the probability of the process is

$$
w \sim \exp \left\{- \frac {2 Z e ^ {2}}{\hbar} \sqrt {\frac {m}{\epsilon}} \mathrm{im} \left[ \sqrt {\frac {2}{E _ {p}}} \cosh^ {- 1} \nu (q _ {0} E _ {p}) - \frac {2}{\sqrt {E}} \cosh^ {- 1} \nu (q _ {0} E) \right] \right\}.\tag{5}
$$

In accordance with the fact that the two inverse hyperbolic cosines here come from (4) and (3), the signs of their imaginary parts must be the same as those of im $v_{p}$ and im $v_{d}$ respectively, and the signs of the latter in the solution of equations (2) are chosen so as to make $\mathrm{im}(S_1 + S_2) > 0$ .

Because $w$ depends exponentially on $E_{n}$ , the total probability of disintegration (with any values of $E_{n}$ and $E_{p} = E - 1 - E_{n}$ ) is given by the minimum absolute value of the exponent as a function of $E_{n}$ . Analysis shows that this occurs when $E_{n} \to 0$ . Then $q_{0} = 1 / (E + 1)$ , and from (5) we find

$$
w \sim \exp \left\{- \frac {2 Z e ^ {2}}{\hbar} \sqrt {\frac {m}{\epsilon}} \left[ \sqrt {\frac {2}{E - 1}} \cos^ {- 1} \sqrt {\frac {E - 1}{E + 1}} - \frac {2}{\sqrt {E}} \cos^ {- 1} \sqrt {\frac {E}{E + 1}} \right] \right\}.
$$

The condition for this formula to be valid is that the exponent should be large compared with unity.

Having calculated the imaginary part of the action $S = S_{1} + S_{2}$ for non-zero values of $E_{n}$ , we can find the energy distribution of the particles released. Near $E_{n} = 0$ , we have†

$$
\operatorname{im} S (E _ {n}) - \operatorname{im} S (0) \approx E _ {n} \left[ \frac {d \operatorname{im} S}{d E _ {n}} \right] E _ {n} = 0.
$$

A calculation of the derivative gives

$$
\frac {\mathrm{d} w}{\mathrm{d} E _ {n}} \sim \exp \left\{- \frac {2 Z e ^ {2}}{\hbar} \sqrt {\frac {m}{\epsilon}} E _ {n} \bigg [ \frac {3 - E}{(E - 1) (E + 1) ^ {2}} + \frac {1}{\sqrt {[ 2 (E - 1) ^ {2} ]}} \cos^ {- 1} \sqrt {\frac {E - 1}{E + 1}} \bigg ] \right\}.
$$

[Source: Quantum Mechanics, §52, Problem 1, English PDF pp. 207–208.]

---
