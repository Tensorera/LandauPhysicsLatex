## 题面

> [中文第 3 卷 · §38 · 第 2 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 3 卷 · §38 · 第 2 题 · 原书 PDF 第 150 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex)

在与时间无关的非简并微扰理论中，求能量本征值的三级修正 $E_n^{(3)}$。

## 解答

### 解题思路

将薛定谔方程投影到未扰动态 $\langle n|$，三级能量由微扰算符与二级波函数的矩阵元给出。这个矩阵元还包含二级波函数沿原态的分量，投影方程右边也有同一项，写全后即可看出它们如何抵消。

### 提取投影方程的三级项

设 $\hat H=\hat H_0+\lambda\hat V$，$V_{mk}=\langle m|\hat V|k\rangle$，并记 $\Delta_{nm}=E_n^{(0)}-E_m^{(0)}$。将态展开为 $\sum_m c_m|m\rangle$，其中 $c_m=\delta_{mn}+\lambda c_m^{(1)}+\lambda^2 c_m^{(2)}+\cdots$。取归一化且 $\langle n|\psi_n\rangle$ 为实的相位约定，使 $c_n^{(1)}=0$。

投影到 $\langle n|$ 给出

$$
\lambda\sum_m V_{nm}c_m=(E_n-E_n^{(0)})c_n.
$$

比较 $\lambda^3$ 项，

$$
V_{nn}c_n^{(2)}+\sum_{m\ne n}V_{nm}c_m^{(2)}
=E_n^{(3)}+E_n^{(1)}c_n^{(2)}.
$$

由于 $E_n^{(1)}=V_{nn}$，含 $c_n^{(2)}$ 的两项抵消，因此

$$
E_n^{(3)}=\sum_{m\ne n}V_{nm}c_m^{(2)}.
$$

### 代入二级波函数系数

对 $m\ne n$，二级投影方程给出 $\Delta_{nm}c_m^{(2)}=\sum_{k\ne n}V_{mk}c_k^{(1)}-V_{nn}c_m^{(1)}$，其中 $c_k^{(1)}=V_{kn}/\Delta_{nk}$。代入上式，并用厄米性 $V_{mn}=V_{nm}^*$，得

$$
E_n^{(3)}
=\sum_{m\ne n}\sum_{k\ne n}
\frac{V_{nm}V_{mk}V_{kn}}{\Delta_{nm}\Delta_{nk}}
-V_{nn}\sum_{m\ne n}\frac{|V_{nm}|^2}{\Delta_{nm}^2}.
$$

这里 $\Delta_{nm}=\hbar\omega_{nm}=-\hbar\omega_{mn}$。第一项的两个频率同时反向时负号抵消，第二项的频率已经平方，因此也可以用 $\omega_{mn}$、$\omega_{kn}$ 表示分母。英文材料中的左端上标 $(2)$ 应为 $(3)$，因为每项都含有三个微扰矩阵元。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Writing out the terms of the third order of smallness in equation (38.4) with $k = n$ , we obtain

$$
E _ {n} ^ {(2)} = \sum_ {k} ^ {\prime} \sum_ {m} ^ {\prime} \frac {V _ {n m} V _ {m k} V _ {k n}}{\hbar^ {2} \omega_ {m n} \omega_ {k n}} - V _ {n n} \sum_ {m} ^ {\prime} \frac {| V _ {n m} | ^ {2}}{\hbar^ {2} \omega_ {m n} {} ^ {2}}.
$$

[Source: Quantum Mechanics, §38, Problem 2, English PDF p. 150.]

---
