## 题面

> [中文第 8 卷 · §64 · 第 3 题 · 原书 PDF 第 296 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s64-problems.tex) / [英文第 8 卷 · §64 · 第 3 题 · 原书 PDF 第 238 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s64-problems.tex)

一个超导圆环起初绕垂直于环面的轴以恒定角速度 $\Omega$ 转动，随后停止。求停止后在圆环中产生的电流。采用高斯单位制。

## 解答

### 解题思路

制动改变了角速度所对应的等效磁通。只要超导环的磁通子量子数保持不变，就可由环流产生的磁通子变化求出制动所产生的电流。

### 磁通子守恒与持续电流

设圆环半径为 $b$，沿初始角速度方向选取环面正法向，并按右手规则取正电流方向。电子的质量为 $m$，电荷为 $-e$，其中 $e>0$。制动产生的等效电动势为 $(2m/e)\pi b^2\dot\Omega$，对应等效磁通

$$
\Phi_{\rm eff}(t)=-\frac{2mc}{e}\pi b^2\Omega(t).
$$

设制动过程中圆环始终保持超导，且磁通子量子数和外加磁通保持不变。在本题采用的自感近似中，环流 $J$ 的磁通为 $LJ/c$，其中 $L$ 是高斯单位制下的自感。于是初末状态满足

$$
\frac{L}{c}(J_{\rm f}-J_{\rm i})
+\Phi_{\rm eff,f}-\Phi_{\rm eff,i}=0.
$$

代入 $\Omega_{\rm i}=\Omega$、$\Omega_{\rm f}=0$，得到

$$
J_{\rm f}-J_{\rm i}
=-\frac{2mc^2}{eL}\pi b^2\Omega.
$$

若制动前没有宏观环流，右式就是停止后的持续电流。负号表示正电流沿初始转动的反向。超导环若原有持续电流，上式给出制动引起的电流增量。

### 细圆环的自感

设圆导线的截面半径为 $a$。当 $a\ll b$ 且超导透入深度相对于 $a$ 可忽略时，细圆环的自感近似为

$$
L=4\pi b\left[\ln\left(\frac{8b}{a}\right)-2\right].
$$

在初始环流为零的情况下，停止后电流的大小为

$$
\boxed{|J_{\rm f}|=
\frac{mc^2 b\Omega}{2e\left[\ln(8b/a)-2\right]}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the condition that the total magnetic flux through the ring be constant (see (54.5)), we have

$$
J = \frac {2 m c ^ {2}}{e L} \Omega \pi b ^ {2} = \frac {m c ^ {2} b \Omega}{2 e [ \log (8 b / a) - 2 ]}.
$$

See the third footnote to §54 concerning the value of L.

---
