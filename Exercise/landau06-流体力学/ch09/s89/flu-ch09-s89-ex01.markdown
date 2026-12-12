## 题面

> [中文第 6 卷 · §89 · 第 1 题 · 原书 PDF 第 398 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s89-problems.tex) / [英文第 6 卷 · §89 · 第 1 题 · 原书 PDF 第 347 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s89-problems.tex)

对比热比为常数的多方气体，在激波静止系中，以 $v_1$、$v_2$ 分别表示气体在激波前、后的法向流速。推导普朗特关系

$$
v_1v_2=c_*^2,
$$

其中 $c_*$ 是由气流总焓确定的临界速度。

## 解答

### 解题思路

能量守恒使激波两侧具有同一个总焓，因而也有同一个 $c_*$。用总焓把两侧的 $p/\rho$ 改写成速度的函数，再代入由质量和动量守恒得到的速度差方程。

### 从守恒条件导出普朗特关系

设 $\gamma>1$ 为比热比，$w$ 为比焓。多方气体满足

$$
w=\frac{\gamma p}{(\gamma-1)\rho}
=\frac{c^2}{\gamma-1},
$$

其中 $c$ 为当地声速。平面激波的切向速度在两侧相同，故它在能量守恒式中抵消。以 $v_i$ 表示法向速度后，守恒量为 $H=w_i+v_i^2/2$。与此总焓对应的临界状态满足 $v=c=c_*$，所以

$$
H=\frac{c_*^2}{\gamma-1}+\frac{c_*^2}{2}
=\frac{\gamma+1}{2(\gamma-1)}c_*^2.
$$

分别解出两侧的压强密度比，得到

$$
\frac{p_i}{\rho_i}
=\frac{\gamma+1}{2\gamma}c_*^2
-\frac{\gamma-1}{2\gamma}v_i^2,
\qquad i=1,2.
$$

质量通量 $j=\rho_1v_1=\rho_2v_2$，法向动量通量守恒给出 $p_1+jv_1=p_2+jv_2$。因此

$$
v_1-v_2=\frac{p_2}{\rho_2v_2}-\frac{p_1}{\rho_1v_1}.
$$

代入上面的 $p_i/\rho_i$，并用 $1/v_2-1/v_1=(v_1-v_2)/(v_1v_2)$，得

$$
v_1-v_2
=(v_1-v_2)
\left(\frac{\gamma+1}{2\gamma}\frac{c_*^2}{v_1v_2}
+\frac{\gamma-1}{2\gamma}\right).
$$

有限强度的激波有 $v_1\ne v_2$。约去速度差，便得到

$$
\boxed{v_1v_2=c_*^2.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since $w + \frac{1}{2}v^{2}$ is continuous at a shock wave, we can define a critical velocity which is the same for gases 1 and 2 by

$$
\frac {\gamma p _ {1}}{(\gamma - 1) \rho_ {1}} + \frac {1}{2} v _ {1} ^ {2} = \frac {\gamma p _ {2}}{(\gamma - 1) \rho_ {2}} + \frac {1}{2} v _ {2} ^ {2} = \frac {\gamma + 1}{2 (\gamma - 1)} c _ {*} ^ {2};
$$

cf. (83.7). Determining $p_{2}/\rho_{2}$ and $p_{1}/\rho_{1}$ from these equations and substituting in

$$
v _ {1} - v _ {2} = \frac {p _ {2}}{\rho_ {2} v _ {2}} - \frac {p _ {1}}{\rho_ {1} v _ {1}}
$$

(obtained by combining (85.1) and (85.2)), we obtain

$$
\frac {\gamma + 1}{2 \gamma} (v _ {1} - v _ {2}) \left(1 - \frac {c _ {*} ^ {2}}{v _ {1} v _ {2}}\right) = 0.
$$

Since $v_{1} \neq v_{2}$ , this gives the required relation.

---
