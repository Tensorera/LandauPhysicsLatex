## 题面

> [中文第 7 卷 · §7 · 第 4 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 4 题 · 原书 PDF 第 31 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

一均匀各向同性空心圆柱管的内、外半径分别为 $R_1$ 和 $R_2$。管内承受均匀压强 $p$，管外无压强。求管的形变。第 4、5、7 题共用条件是圆柱体保持固定长度，无纵向形变。这里求沿轴向均匀的管段内的形变。

## 解答

### 解题思路

固定长度给出 $\varepsilon_{zz}=0$，均匀内压使位移只沿径向并只依赖半径。先由径向平衡求位移的形式，再用内、外壁的径向应力条件定出两个系数。

### 位移与内外壁条件

取柱轴为 $z$ 轴，位移写成 $\mathbf u=u(r)\mathbf e_r$。设 $E,\nu$ 分别为杨氏模量和泊松比，拉梅常数为

$$
\lambda=\frac{E\nu}{(1+\nu)(1-2\nu)},\qquad
\mu=\frac{E}{2(1+\nu)}.
$$

无体力时，径向位移的旋度为零，平衡方程给出 $\nabla(\nabla\cdot\mathbf u)=0$。因此

$$
\frac{1}{r}\frac{\mathrm d(ru)}{\mathrm dr}=2a,\qquad
u(r)=ar+\frac{b}{r}.
$$

非零应变为 $\varepsilon_{rr}=a-b/r^2$ 和 $\varepsilon_{\varphi\varphi}=a+b/r^2$。由三维胡克定律，

$$
\sigma_{rr}=2(\lambda+\mu)a-\frac{2\mu b}{r^2},\qquad
\sigma_{\varphi\varphi}=2(\lambda+\mu)a+\frac{2\mu b}{r^2},
\qquad
\sigma_{zz}=2\lambda a.
$$

用 $\sigma_{rr}(R_1)=-p$、$\sigma_{rr}(R_2)=0$，得

$$
2\mu b\left(\frac{1}{R_1^2}-\frac{1}{R_2^2}\right)=p,\qquad
2(\lambda+\mu)a=\frac{2\mu b}{R_2^2}.
$$

因此，所求径向位移为 $u(r)=ar+b/r$，其中

$$
a=\frac{pR_1^2}{R_2^2-R_1^2}\frac{(1+\nu)(1-2\nu)}{E},\qquad
b=\frac{pR_1^2R_2^2}{R_2^2-R_1^2}\frac{1+\nu}{E}.
$$

### 管壁中的应力

令 $A=pR_1^2/(R_2^2-R_1^2)$。将系数代回应力式，得到

$$
\sigma_{rr}=A\left(1-\frac{R_2^2}{r^2}\right),\qquad
\sigma_{\varphi\varphi}=A\left(1+\frac{R_2^2}{r^2}\right),\qquad
\sigma_{zz}=2\nu A.
$$

径向应力从内壁的 $-p$ 增至外壁的 $0$，环向应力在整个管壁内均为拉应力。轴向应力也可由 $\varepsilon_{zz}=0$ 得到，此时 $\sigma_{zz}=\nu(\sigma_{rr}+\sigma_{\varphi\varphi})$，对应维持固定长度所需的轴向约束。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use cylindrical co-ordinates, with the z-axis along the axis of the pipe. When the pressure is uniform along the pipe, the deformation is a purely radial displacement $u_{r} = u(r)$ . Similarly to Problem 2, we have

$$
\operatorname{div} \mathbf {u} = \frac {1}{r} \frac {\mathrm{d} (r u)}{\mathrm{d} r} = \text { constant } \equiv 2 a.
$$

Hence $u = ar + b / r$ . The non-zero components of the strain tensor are (see formulae (1.8)) $u_{rr} = \mathrm{d}u / \mathrm{d}r = a - b / r^2$ , $u_{\phi \phi} = u / r = a + b / r^2$ . From the conditions $\sigma_{rr} = 0$ at $r = R_2$ , and $\sigma_{rr} = -p$ at $r = R_1$ , we find

$$
a = \frac {p R _ {1} ^ {2}}{R _ {2} ^ {2} - R _ {1} ^ {2}}. \frac {(1 + \sigma) (1 - 2 \sigma)}{E}, \quad b = \frac {p R _ {1} ^ {2} R _ {2} ^ {2}}{R _ {2} ^ {2} - R _ {1} ^ {2}}. \frac {1 + \sigma}{E}.
$$

† In Problems 4, 5 and 7 it is assumed that the length of the cylinder is maintained constant, so that there is no longitudinal deformation.

The stress distribution is given by the formulae

$$
\begin{array}{c} \sigma_ {r r} = \frac {p R _ {1} ^ {2}}{R _ {2} ^ {2} - R _ {1} ^ {2}} \bigg (1 - \frac {R _ {2} ^ {2}}{r ^ {2}} \bigg), \qquad \sigma_ {\phi \phi} = \frac {p R _ {1} ^ {2}}{R _ {2} ^ {2} - R _ {1} ^ {2}} \bigg (1 + \frac {R _ {2} ^ {2}}{r ^ {2}} \bigg), \\ \sigma_ {z z} = 2 p \sigma R _ {1} ^ {2} / (R _ {2} ^ {2} - R _ {1} ^ {2}). \end{array}
$$

---
