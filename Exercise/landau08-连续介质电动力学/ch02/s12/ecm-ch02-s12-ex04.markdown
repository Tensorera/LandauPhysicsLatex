## 题面

> [中文第 8 卷 · §12 · 第 4 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex) / [英文第 8 卷 · §12 · 第 4 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex)

一块各向同性介电薄板置于垂直板面的电场中，其总体积保持不变。沿用平行平面薄板的几何条件，求固定板面间电势差时的热容量 $\mathcal C_\varphi$ 与固定法向电位移时的热容量 $\mathcal C_D$ 之差。按题中的平板模型，固定总体积时厚度也固定。

## 解答

### 解题思路

厚度固定时，板面间电势差固定就等价于板内场强 $E$ 固定。定 $D$ 升温时，介电常量会变，$E=D/\varepsilon$ 随之改变。用定体积下的熵公式求出这一场强变化对熵温度导数的贡献。

### 两种约束下的温度导数

取高斯单位制，记薄板体积为 $V$、厚度为 $l$，密度取无场均匀值 $\rho=M/V$。按照相似伸缩的平板模型，体积固定时 $l$ 固定，因此 $\varphi=El$ 给出 $\mathcal C_\varphi=\mathcal C_E$。若允许板面面积与厚度在恒定体积下分别变化，仅凭体积条件无法得出这一等价关系。

平板近似下，板内电场均匀。由定体积介电体的熵公式，记 $\varepsilon_T=(\partial\varepsilon/\partial T)_\rho$，有

$$
S=S_0(V,T)+\frac{VE^2}{8\pi}\varepsilon_T,\qquad
\left(\frac{\partial S}{\partial E}\right)_{V,T}
=\frac{VE}{4\pi}\varepsilon_T.
$$

在定 $D$ 的条件下，对 $D=\varepsilon E$ 求温度导数，得到

$$
0=\varepsilon\left(\frac{\partial E}{\partial T}\right)_{V,D}
+E\varepsilon_T,
\qquad
\left(\frac{\partial E}{\partial T}\right)_{V,D}
=-\frac{E}{\varepsilon}\varepsilon_T.
$$

在同一 $V,T,E$ 状态下比较两种热容量，链式法则给出

$$
\begin{aligned}
\mathcal C_\varphi-\mathcal C_D
&=T\left[
\left(\frac{\partial S}{\partial T}\right)_{V,E}
-\left(\frac{\partial S}{\partial T}\right)_{V,D}
\right]\\
&=-T\left(\frac{\partial S}{\partial E}\right)_{V,T}
\left(\frac{\partial E}{\partial T}\right)_{V,D}\\
&=\frac{TVE^2}{4\pi\varepsilon}
\left(\frac{\partial\varepsilon}{\partial T}\right)_\rho^2.
\end{aligned}
$$

真空一侧的法向外场 $E_0$ 与板内的 $D$ 相等，故 $E=E_0/\varepsilon$，结果也可写成

$$
\boxed{
\mathcal C_\varphi-\mathcal C_D
=\frac{TVE_0^2}{4\pi\varepsilon^3}
\left(\frac{\partial\varepsilon}{\partial T}\right)_\rho^2.
}
$$

对 $\varepsilon>0$ 的静电介质，此差值非负。在温度改变而介电常量在该点保持不变时，两种路径的场强变化相同，差值为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the volume, and therefore the thickness, of the disc are constant, differentiation for constant potential difference is equivalent to differentiation for constant field $E$ . Using the formula of Problem 3 for the entropy we have

$$
\mathcal {C} _ {E} - \mathcal {C} _ {D} = \frac {T V E ^ {2}}{4 \pi \varepsilon} \bigg (\frac {\partial \varepsilon}{\partial T} \bigg) _ {\rho} ^ {2} = \frac {T V \mathfrak {E} ^ {2}}{4 \pi \varepsilon^ {3}} \bigg (\frac {\partial \varepsilon}{\partial T} \bigg) _ {\rho} ^ {2}.
$$

---
