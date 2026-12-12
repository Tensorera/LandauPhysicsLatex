## 题面

> [中文第 8 卷 · §73 · 第 1 题 · 原书 PDF 第 329 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s73-problems.tex) / [英文第 8 卷 · §73 · 第 1 题 · 原书 PDF 第 265 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s73-problems.tex)

对热力学上为理想气体、且热容比 $c_p/c_v=5/3$ 的单原子气体，求平行激波失去可演化性时上游速度 $v_1$ 的范围。平行激波两侧的磁场均沿激波面法向，$v_1$ 为激波静止系中的上游法向流速。采用高斯单位制。

## 解答

### 解题思路

平行激波的法向守恒条件给出普通气体激波的压缩关系，由此可把下游速度和下游阿尔文速度都写成 $v_1$ 的函数。再比较两侧的阿尔文特征速度 $v_i-u_{\mathrm A i}$，找出横向扰动无法由跳跃条件普遍匹配的区间。

### 压缩支上的下游状态

下标 $1,2$ 分别表示上游、下游，取气体沿正法向穿过激波，故 $v_1,v_2>0$。记压力为 $P_i$、密度为 $\rho_i$，普通声速为 $u_{0i}=\sqrt{5P_i/(3\rho_i)}$，法向阿尔文速度为 $u_{\mathrm A i}=|H_n|/\sqrt{4\pi\rho_i}$。法向磁场 $H_n$ 连续，其法向应力在两侧相消。气流与磁场平行，能流中的磁场贡献也消去。用比焓 $w=5P/(2\rho)$，质量、动量和能量守恒写成

$$
\begin{aligned}
\rho_1v_1&=\rho_2v_2,\\
P_1+\rho_1v_1^2&=P_2+\rho_2v_2^2,\\
v_1^2+\frac{5P_1}{\rho_1}&=v_2^2+\frac{5P_2}{\rho_2}.
\end{aligned}
$$

前两式给出 $\rho_2=\rho_1v_1/v_2$ 和 $P_2=P_1+\rho_1v_1(v_1-v_2)$。代入能量式、乘以 $v_1$ 并因式分解，得到

$$
(v_1-v_2)\left(v_1^2+3u_{01}^2-4v_1v_2\right)=0.
$$

取有压缩的激波支 $v_2<v_1$，得

$$
v_2=\frac{v_1^2+3u_{01}^2}{4v_1},
\qquad v_1>u_{01}.
$$

由压力和密度的跳跃关系，

$$
u_{02}^2=\frac{(5v_1^2-u_{01}^2)(v_1^2+3u_{01}^2)}{16v_1^2},
\qquad
u_{\mathrm A2}=u_{\mathrm A1}\sqrt{\frac{v_2}{v_1}}.
$$

特别地，$u_{02}^2/v_2^2=(5v_1^2-u_{01}^2)/(v_1^2+3u_{01}^2)>1$。所以压缩支总满足 $v_1>u_{01}$、$v_2<u_{02}$。

### 阿尔文特征的匹配与速度区间

沿磁场传播时，快、慢磁声速度分别是 $u_0$ 与 $u_{\mathrm A}$ 中的较大者与较小者。在线性扰动中，平行激波的纵向声学条件与两个横向偏振的条件分开。对每个横向偏振，两条跨激波的条件来自切向动量通量和切向电场的连续，阿尔文特征在激波系中的速度为 $v_i\pm u_{\mathrm A i}$。

若上游为超阿尔文流、下游为亚阿尔文流，则上游两条横向特征均指向激波，下游的 $v_2-u_{\mathrm A2}$ 也指向激波。给定这些入射扰动后，仅剩一个向下游传播的振幅可供调节，通常无法满足两条横向条件。若两侧同为超阿尔文流或同为亚阿尔文流，每个偏振都有两个离开激波的振幅可供匹配。对于压缩支，$v_2/u_{\mathrm A2}=\sqrt{v_2/v_1}\,(v_1/u_{\mathrm A1})$，因此上游亚阿尔文而下游超阿尔文的情形不会出现。

下游的临界速度由

$$
\frac{v_2}{u_{\mathrm A2}}
=\frac{\sqrt{v_1v_2}}{u_{\mathrm A1}}
=\frac{\sqrt{v_1^2+3u_{01}^2}}{2u_{\mathrm A1}}
$$

确定。当 $u_{\mathrm A1}>u_{01}$ 时，上游超阿尔文且下游亚阿尔文的条件合起来给出

$$
\boxed{u_{\mathrm A1}<v_1<
\sqrt{4u_{\mathrm A1}^2-3u_{01}^2}}.
$$

图 44 中，这一区间对应平行激波支上的粗虚线。区间左侧的压缩支是慢激波，右侧是快激波。左端 $v_1=u_{\mathrm A1}$ 和右端 $v_2=u_{\mathrm A2}$ 各有一条阿尔文特征相对于激波静止，是上述严格不等式的临界点。当 $u_{\mathrm A1}\le u_{01}$ 时，所有非平凡压缩激波均为可演化的快激波，图 43 对应其中 $u_{\mathrm A1}<u_{01}$ 的情形。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For such a gas, the heat function $w = 5P / 2\rho$ , and the boundary conditions (70.1)-(70.3) become

$$
\rho_ {1} v _ {1} = \rho_ {2} v _ {2}, P _ {1} + \rho_ {1} v _ {1} ^ {2} = P _ {2} + \rho_ {2} v _ {2} ^ {2}, v _ {1} ^ {2} + 5 P _ {1} / \rho_ {1} = v _ {2} ^ {2} + 5 P _ {2} / \rho_ {2}.
$$

Hence $v_{2} = (v_{1}^{2} + 3u_{01}^{2})$ . $4v_{1}$ , where $u_{0} = \sqrt{(5P / 3\rho)}$ is the ordinary velocity of sound, and

$$
\begin{array}{r l} & u _ {A 2} = \sqrt {(\rho_ {1} / \rho_ {2}) u _ {A 1}} = \sqrt {(v _ {1} ^ {2} + 3 u _ {0 1} ^ {2}) u _ {A 1} / 2 v _ {1}}, \\ & u _ {0 2} = \sqrt {\{(5 v _ {1} ^ {2} - u _ {0 1} ^ {2}) (v _ {1} ^ {2} + 3 u _ {0 1} ^ {2}) \} / 4 v _ {1}}, \\ & u _ {f 1} = \max (u _ {0 1}, u _ {A 1}), \quad u _ {s 1} = \min (u _ {0 1}, u _ {A 1}), \\ & u _ {f 2} = \max (u _ {0 2}, u _ {A 2}), \quad u _ {s 2} = \min (u _ {0 2}, u _ {A 2}). \end{array}
$$

When $u_{A1} < u_{01}$ , the shock wave is fast and always evolutionary. Figure 43 shows the approximate form of the functions $v_{2}(v_{1})$ (thick curve) and $u_{A2}(v_{1}), u_{f2}(v_{1}) = u_{02}(v_{1})$ in this case; the slanting dot-and-dash line bisects the right angle.

Figure 44 shows a corresponding diagram for the case $u_{A1} > v_{0.1}$ . The thin curves are again the functions $u_{A2}(v_1)$ and $u_{A2}(v_2)$ ; the various parts of these curves are marked to show whether $u_{A2}$ or $u_{A2}$ coincides with them. The thick continuous curve is the function $v_2(v_1)$ for the evolutionary ranges; the left-hand and right-hand parts correspond to slow and fast shock waves respectively. The thick dashed curve is the non-evolutionary range $u_{A1} < v_1 < \sqrt{(4u_{A1}^2 - 3u_{0.1})}$ , ending on the right at the point $v_2 = u_{A2}$ .

<!-- Source figure: PDF p. 266, v08_0161_0320, block 1960, bbox [97, 604, 497, 842] -->
FIG. 43

<!-- Source figure: PDF p. 266, v08_0161_0320, block 1961, bbox [614, 610, 985, 835] -->
FIG. 44

<!-- Source footnote, PDF p. 266 -->
† See Problem 2 as regards the segment BB.

---
