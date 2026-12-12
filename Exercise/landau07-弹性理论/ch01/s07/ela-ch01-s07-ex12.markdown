## 题面

> [中文第 7 卷 · §7 · 第 12 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 12 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

无限大、均匀、各向同性的弹性介质中有一个半径为 $R$ 的球形空腔。介质在无限远处具有给定的均匀形变，空腔壁无外加面力。试确定介质中的应力分布。

## 解答

### 解题思路

把远场应力分成各向相同的正应力和无迹的偏应力。前者产生球对称位移，后者在孔壁上的牵引可写成两个独立的角向项。对偏应力构造随距离衰减的位移，再让这两项在孔壁上各自抵消，就能确定全部待定系数。

### 分解远场应力

用 $\nu$ 表示泊松比，$E$ 表示杨氏模量，$\mu=E/[2(1+\nu)]$ 和 $\lambda=2\mu\nu/(1-2\nu)$ 为拉梅常数。以下重复指标求和，拉应力取正。若给定的远场应变为 $\varepsilon_{ij}^{(0)}$，则相应的远场应力为

$$
T_{ij}=2\mu\varepsilon_{ij}^{(0)}+\lambda\varepsilon_{kk}^{(0)}\delta_{ij}
=p\,\delta_{ij}+S_{ij},
\qquad p=\frac{T_{kk}}{3},\qquad S_{kk}=0.
$$

取球心为原点，$r=|\boldsymbol x|$，$n_i=x_i/r$。在线弹性范围内，可分别求 $p\,\delta_{ij}$ 和 $S_{ij}$ 对应的应力后叠加。

### 各向均匀拉伸或压缩

球对称位移 $u_r=ar+b/r^2$ 来自无体力平衡方程 $(u_r'+2u_r/r)'=0$。其径向应变为 $a-2b/r^3$，两个切向应变均为 $a+b/r^3$。令 $K=\lambda+2\mu/3$ 为体积模量，由胡克定律得到

$$
\sigma_{rr}=3Ka-\frac{4\mu b}{r^3},
\qquad
\sigma_{\theta\theta}=\sigma_{\varphi\varphi}=3Ka+\frac{2\mu b}{r^3}.
$$

远处的应力给出 $3Ka=p$，孔壁条件 $\sigma_{rr}(R)=0$ 给出 $4\mu b=pR^3$。所以这一部分的应力为

$$
\boxed{
\sigma_{ij}^{\mathrm{vol}}
=p\left[\delta_{ij}+\frac{R^3}{2r^3}
                   \bigl(\delta_{ij}-3n_i n_j\bigr)\right].
}
$$

取 $p<0$ 即为各向均匀压缩。孔壁上的两个切向应力都等于远场相应应力的 $3/2$ 倍。

### 构造偏应力引起的位移修正

对应于远场 $S_{ij}$ 的均匀位移为 $u_i^{(0)}=S_{ij}x_j/(2\mu)$。加入一个在无穷远处趋于零的修正 $w_i$，取

$$
w_i=A S_{ij}\partial_j\frac{1}{r}
+B S_{jk}\partial_i\partial_j\partial_k\frac{1}{r}
+C S_{jk}\partial_i\partial_j\partial_k r.
$$

这样选取的依据是 $r>R$ 时 $\Delta(1/r)=0$、$\Delta r=2/r$，故三项都是衰减的双调和矢量。接下来直接检验它们能否同时满足平衡方程和孔壁的两个牵引条件。

对上式取拉普拉斯和散度，得到

$$
\Delta w_i=2C S_{jk}\partial_i\partial_j\partial_k\frac{1}{r},
\qquad
\partial_i w_i=(A+2C)S_{jk}\partial_j\partial_k\frac{1}{r}.
$$

代入 $(1-2\nu)\Delta w_i+\partial_i\partial_jw_j=0$，得到 $A=-4(1-\nu)C$。记

$$
v_i=S_{ij}n_j,\qquad q=S_{ij}n_i n_j.
$$

利用 $\partial_j(1/r)=-n_j/r^2$ 和 $\partial_j n_i=(\delta_{ij}-n_i n_j)/r$，并用 $S_{kk}=0$ 消去迹项，有

$$
S_{jk}\partial_i\partial_j\partial_k\frac{1}{r}
=\frac{6v_i-15q n_i}{r^4},
\qquad
S_{jk}\partial_i\partial_j\partial_k r
=\frac{-2v_i+3q n_i}{r^2}.
$$

于是 $w_i=f(r)v_i+g(r)q n_i$，其中

$$
f(r)=\frac{2(1-2\nu)C}{r^2}+\frac{6B}{r^4},
\qquad
g(r)=\frac{3C}{r^2}-\frac{15B}{r^4}.
$$

### 用孔壁条件确定系数

由 $\partial_j v_i=(S_{ij}-v_i n_j)/r$ 和 $\partial_jq=2(v_j-qn_j)/r$，位移梯度为

$$
\partial_j w_i
=\frac{f}{r}S_{ij}
+\left(f'-\frac{f}{r}\right)v_i n_j
+\frac{2g}{r}v_j n_i
+\left(g'-\frac{3g}{r}\right)q n_i n_j+\frac{g}{r}q\delta_{ij}.
$$

因此 $\nabla\cdot\boldsymbol w=dq$，其中 $d=f'-f/r+g'+2g/r=-6(1-2\nu)C/r^3$。修正应力为 $\mu(\partial_jw_i+\partial_iw_j)+\lambda dq\delta_{ij}$。加上远场应力 $S_{ij}$ 再与 $n_j$ 缩并，得

$$
\begin{aligned}
\sigma_{ij}^{\mathrm{dev}}n_j
&=\left[1+\mu\left(f'+\frac{f+2g}{r}\right)\right]v_i
+\left[\mu\left(f'-\frac{f}{r}+2g'-\frac{2g}{r}\right)+\lambda d\right]q n_i\\
&=\left[1+\mu\left(\frac{4(1+\nu)C}{r^3}-\frac{48B}{r^5}\right)\right]v_i
+\mu\left(-\frac{24C}{r^3}+\frac{120B}{r^5}\right)q n_i.
\end{aligned}
$$

把 $v_i$ 写成切向部分 $v_i-qn_i$ 加径向部分 $qn_i$，可见无面力条件要求两个系数在 $r=R$ 同时为零。由第二个系数求出 $B$，再代入第一个系数，得到

$$
B=\frac{CR^2}{5},
\qquad
C=\frac{5R^3}{4\mu(7-5\nu)}
=\frac{5R^3(1+\nu)}{2E(7-5\nu)}.
$$

### 应力分布和孔壁应力

令 $\eta=R/r$。将 $f$、$g$ 代入胡克定律并合并同类项，得到

$$
\boxed{
\begin{aligned}
\sigma_{ij}^{\mathrm{dev}}
={}&\left[1+\frac{5(1-2\nu)\eta^3+3\eta^5}{7-5\nu}\right]S_{ij}\\
&+\frac{15\eta^3}{7-5\nu}(\nu-\eta^2)(v_i n_j+v_j n_i)\\
&+\frac{15\eta^3}{2(7-5\nu)}(-5+7\eta^2)q n_i n_j\\
&+\frac{15\eta^3}{2(7-5\nu)}(1-2\nu-\eta^2)q\delta_{ij}.
\end{aligned}
}
$$

总应力为 $\sigma_{ij}=\sigma_{ij}^{\mathrm{vol}}+\sigma_{ij}^{\mathrm{dev}}$。在 $r=R$ 处，应力满足 $\sigma_{ij}n_j=0$。当 $r\to\infty$ 时，应力趋于 $T_{ij}$，孔腔引起的应力修正以 $(R/r)^3$ 或更快的速度衰减。

孔壁应力可用切向投影 $P_{ij}=\delta_{ij}-n_i n_j$ 简写。令 $q_T=T_{kl}n_kn_l$，则在 $r=R$ 代入 $S_{ij}=T_{ij}-p\delta_{ij}$ 后得到

$$
\boxed{
\sigma_{ij}(R)=\frac{15}{7-5\nu}
\left[(1-\nu)P_{ik}T_{kl}P_{lj}
-\nu q_T P_{ij}+\frac{5\nu-1}{10}T_{kk}P_{ij}\right].
}
$$

例如，若远处仅有沿 $z$ 轴的拉应力 $T_{zz}=T>0$，则孔壁上较大的切向主应力沿 $z$ 轴在切平面内的投影方向。由上式，其大小为

$$
\frac{15T}{7-5\nu}\left[(1-\nu)(1-n_z^2)-\nu n_z^2+\frac{5\nu-1}{10}\right].
$$

它随 $n_z^2$ 增大而减小，在赤道 $n_z=0$ 处达到孔壁上的最大值。此处 $z$ 方向恰为切向，故

$$
\boxed{\sigma_{zz}(R,\ n_z=0)=\frac{27-15\nu}{2(7-5\nu)}\,T.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A general homogeneous deformation can be represented as a combination of a homogeneous hydrostatic extension (or compression) and a homogeneous shear. The former has been considered in Problem 2, so that we need only consider a homogeneous shear.

Let $\sigma_{ik}^{(0)}$ be the homogeneous stress field which would be found in all space if the cavity were absent: in a pure shear $\sigma_{ii}^{(0)} = 0$ . The corresponding displacement vector is denoted by $\mathbf{u}^{(0)}$ , and we seek the required solution in the form $\mathbf{u} = \mathbf{u}^{(0)} + \mathbf{u}^{(1)}$ , where the function $\mathbf{u}^{(1)}$ arising from the presence of the cavity is zero at infinity.

Any solution of the biharmonic equation can be written as a linear combination of centrally symmetrical solutions and their spatial derivatives of various orders. The functions $r^2$ , $r, 1, 1/r$ are independent centrally symmetrical solutions. Hence the most general form of a biharmonic vector $\mathbf{u}^{(1)}$ , depending only on the components of the constant tensor $\sigma_{ik}^{(0)}$ as parameters and vanishing at infinity, is

$$
u _ {i} ^ {(1)} = A \sigma_ {i k} ^ {(0)} \frac {\partial}{\partial x _ {k}} \left(\frac {1}{r}\right) + B \sigma_ {k l} ^ {(0)} \frac {\partial^ {3}}{\partial x _ {i} \partial x _ {k} \partial x _ {l}} \left(\frac {1}{r}\right) + C \sigma_ {k l} ^ {(0)} \frac {\partial^ {3}}{\partial x _ {i} \partial x _ {k} \partial x _ {l}} r.\tag{1}
$$

Substituting this expression in equation (7.4), we obtain

$$
(1 - 2 \sigma) \frac {\partial^ {2} u _ {i}}{\partial x _ {l} ^ {2}} + \frac {\partial}{\partial x _ {i}} \frac {\partial u _ {l}}{\partial x _ {l}} = [ 2 (1 - 2 \sigma) C + (A + 2 C) ] \sigma_ {k l} ^ {(0)} \frac {\partial^ {3}}{\partial x _ {i} \partial x _ {k} \partial x _ {l}} \frac {1}{r} = 0,
$$

whence $A = -4C(1 - \sigma)$ . Two further relations between the constants $A, B, C$ are obtained from the condition at the surface of the cavity: $(\sigma_{ik}^{(0)} + \sigma_{ik}^{(1)})n_k = 0$ for $r = R$ (R being the radius of the cavity, the origin at its centre, and n a unit vector parallel to r). A somewhat lengthy calculation, using (1), gives the following values:

$$
B = C R ^ {2} / 5, \qquad C = 5 R ^ {3} (1 + \sigma) / 2 E (7 - 5 \sigma).
$$

The final expression for the stress distribution is

$$
\begin{array}{l} \sigma_ {i k} = \sigma_ {i k} ^ {(0)} \left\{1 + \frac {5 (1 - 2 \sigma)}{7 - 5 \sigma} \left(\frac {R}{r}\right) ^ {3} + \frac {3}{7 - 5 \sigma} \left(\frac {R}{r}\right) ^ {5} \right\} + \\ \quad + \frac {1 5}{7 - 5 \sigma} \left(\frac {R}{r}\right) ^ {3} \left\{\sigma - \left(\frac {R}{r}\right) ^ {2} \right\} (\sigma_ {i l} ^ {(0)} n _ {k} n _ {l} + \sigma_ {k l} ^ {(0)} n _ {l} n _ {i}) + \\ \quad + \frac {1 5}{2 (7 - 5 \sigma)} \left(\frac {R}{r}\right) ^ {3} \left\{- 5 + 7 \left(\frac {R}{r}\right) ^ {2} \right\} \sigma_ {l m} ^ {(0)} n _ {l} n _ {m} n _ {i} n _ {k} + \\ \quad + \frac {1 5}{2 (7 - 5 \sigma)} \left(\frac {R}{r}\right) ^ {3} \left\{1 - 2 \sigma - \left(\frac {R}{r}\right) ^ {2} \right\} \delta_ {i k} \sigma_ {l m} ^ {(0)} n _ {l} n _ {m}. \end{array}
$$

In order to obtain the stress distribution for arbitrary $\sigma_{ik}^{(0)}$ (not a pure shear), $\sigma_{ik}^{(0)}$ in this expression must be replaced by $\sigma_{ik}^{(0)} - \frac{1}{3}\delta_{ik}\sigma_{ll}^{(0)}$ , and the expression

$$
\frac {1}{3} \sigma_ {l l} ^ {(0)} \left[ \delta_ {i k} + \frac {R ^ {3}}{2 r ^ {3}} (\delta_ {i k} - 3 n _ {i} n _ {k}) \right]
$$

corresponding to a deformation homogeneous at infinity (cf. Problem 2) must be added. We may give here the general formula for the stresses at the surface of the cavity:

$$
\begin{array}{l} \sigma_ {i k} = \frac {1 5}{7 - 5 \sigma} \Bigg \{(1 - \sigma) (\sigma_ {i k} ^ {(0)} - \sigma_ {i l} ^ {(0)} n _ {l} n _ {k} - \sigma_ {k l} ^ {(0)} n _ {l} n _ {i}) + \\ + \sigma_ {l m} ^ {(0)} n _ {l} n _ {m} n _ {i} n _ {k} - \sigma \sigma_ {l m} ^ {(0)} n _ {l} n _ {m} \delta_ {i k} + \frac {5 \sigma - 1}{1 0} \sigma_ {l l} ^ {(0)} (\delta_ {i k} - n _ {i} n _ {k}) \Bigg \}. \end{array}
$$

Near the cavity, the stresses considerably exceed the stresses at infinity, but this extends over only a short distance (the concentration of stresses). For example, if the medium is subjected to a homogeneous extension (only $\sigma_{zz}^{(0)}$ different from zero), the greatest stress occurs on the equator of the cavity, where

$$
\sigma_ {z z} = \frac {2 7 - 1 5 \sigma}{2 (7 - 5 \sigma)} \sigma_ {z z} ^ {(0)}.
$$

---
