## 题面

> [中文第 7 卷 · §7 · 第 7 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 7 题 · 原书 PDF 第 32 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

一均匀各向同性实心圆柱体受到非均匀加热，求其形变。取半径为 $R$，温差分布为 $T(r)$，即温度轴对称且沿轴向均匀。外圆柱面无外加面力，圆柱保持固定长度，无纵向形变。温差相对于所选的均匀参考状态定义，可取侧面温度为参考温度。

## 解答

### 解题思路

利用 $\varepsilon_{zz}=0$ 将问题化为柱坐标下的径向热弹性平衡。先求出位移中由半径 $r$ 以内的温度决定的部分，再由侧面零径向应力求出剩下的线性项。

### 径向平衡与轴线条件

设 $\alpha$ 为体膨胀系数，$\nu$ 为泊松比，$\lambda,\mu$ 为拉梅常数，并记 $K=\lambda+2\mu/3$、$M=\lambda+2\mu$。位移为 $\mathbf u=u(r)\mathbf e_r$，其旋度为零，体积应变为

$$
e=\nabla\cdot\mathbf u=u'+\frac{u}{r}
=\frac{1}{r}\frac{\mathrm d(ru)}{\mathrm dr}.
$$

应力为 $\sigma_{ij}=2\mu\varepsilon_{ij}+(\lambda e-K\alpha T)\delta_{ij}$。无体力平衡给出 $M e'=K\alpha T'$，因此

$$
e=\beta T+c,\qquad
\beta=\frac{K\alpha}{M}
=\frac{\alpha(1+\nu)}{3(1-\nu)}.
$$

将 $(ru)'=r(\beta T+c)$ 从轴线起积分。轴线处位移有限，积分中不能保留 $1/r$ 的齐次项，于是

$$
u(r)=\frac{\beta}{r}J(r)+\frac{c}{2}r,\qquad
J(r)=\int_0^r T(s)s\,\mathrm ds.
$$

### 自由侧面与最终位移

由 $u'=e-u/r$，径向应力为

$$
\sigma_{rr}
=2\mu u'+\lambda e-K\alpha T
=Me-2\mu\frac{u}{r}-K\alpha T
=(\lambda+\mu)c-2\mu\beta\frac{J(r)}{r^2}.
$$

用 $\sigma_{rr}(R)=0$ 求得 $c=2\mu\beta J(R)/[(\lambda+\mu)R^2]$。再利用 $\mu/(\lambda+\mu)=1-2\nu$，得到

$$
u(r)=\frac{\alpha(1+\nu)}{3(1-\nu)}
\left[
\frac{1}{r}\int_0^r T(s)s\,\mathrm ds
+(1-2\nu)\frac{r}{R^2}\int_0^R T(s)s\,\mathrm ds
\right].
$$

第一个积分的上限应为 $r$。对轴线附近有界的温度，$J(r)=O(r^2)$，所以 $u(r)=O(r)$。若按给出的中文公式取上限为 $R$，一般会多出轴线处发散的 $J(R)/r$ 项。若温差处处为 $T_*$，结果化为 $u(r)=\alpha(1+\nu)T_*r/3$，其中的 $1+\nu$ 体现了固定长度时轴向热应力对横向变形的影响。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We similarly have in cylindrical co-ordinates

$$
u = \alpha \frac {1 + \sigma}{3 (1 - \sigma)} \left\{\frac {1}{r} \int_ {0} ^ {r} T (r) r \mathrm{d} r + (1 - 2 \sigma) \frac {r}{R ^ {2}} \int_ {0} ^ {R} T (r) r \mathrm{d} r \right\}.
$$

---
