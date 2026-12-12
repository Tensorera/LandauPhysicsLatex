## 题面

> [中文第 2 卷 · §78 · 第 4 题 · 原书 PDF 第 257 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 4 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

自然光被自由电荷散射，求散射光的退偏振度。取经典弱波散射条件，并按式（50.9）以两个互不相干的线偏振分量中较弱者与较强者的强度之比定义退偏振度。

## 解答

### 解题思路

以散射平面为基准分解入射电场。散射电场沿入射电场在观察方向垂面上的投影，所以只需求两种入射偏振在这一投影下各保留多少强度。

### 求两个偏振分量的强度比

设 $\boldsymbol n$ 和 $\boldsymbol n'$ 分别为入射和散射方向，$\vartheta$ 为它们的夹角。散射平面由这两个方向张成。记入射电场在此平面内和垂直于此平面的分量分别为 $\boldsymbol E_\parallel$ 和 $\boldsymbol E_\perp$。自然光的这两个分量互不相干，且

$$
\langle|\boldsymbol E_\parallel|^2\rangle
=\langle|\boldsymbol E_\perp|^2\rangle.
$$

$\boldsymbol E_\perp$ 本身垂直于 $\boldsymbol n'$，其投影长度保持不变。平面内的 $\boldsymbol E_\parallel$ 垂直于 $\boldsymbol n$，所以它与 $\boldsymbol n'$ 的点积平方为 $|\boldsymbol E_\parallel|^2\sin^2\vartheta$。因此，散射光中两个线偏振分量的强度满足

$$
I_\parallel\propto\langle|\boldsymbol E_\parallel|^2\rangle\cos^2\vartheta,
\qquad
I_\perp\propto\langle|\boldsymbol E_\perp|^2\rangle.
$$

两个分量的比例系数相同，故

$$
\boxed{\rho=\frac{I_\parallel}{I_\perp}=\cos^2\vartheta.}
$$

直角散射时，散射光只含垂直于散射平面的线偏振分量。正向和反向散射时，两种横向线偏振的强度相等，结果可由相应角度的极限得到。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: From symmetry considerations, it is clear that the two incoherent polarized components of the scattered light (see § 50) will be linearly polarized: one in the plane of scattering (the plane passing through the incident and scattered waves) and the other perpendicular to this plane. The intensities of these components are determined by the components of the field of the incident wave in the plane of scattering $(\mathbf{E}_{\parallel})$ and perpendicular to it $(\mathbf{E}_{\perp})$ , and, according to (78.3), are proportional respectively to

$$
(\mathbf {E} _ {\parallel} \times \mathbf {n}) ^ {2} = E _ {\parallel} ^ {2} \cos^ {2} \Theta \quad \text { and } \quad (\mathbf {E} _ {\perp} \times \mathbf {n}) ^ {2} = E _ {\perp} ^ {2}
$$

(where $\Theta$ is the angle of scattering). Since for the ordinary incident light, $\overline{E}_{\parallel}^{2} = \overline{E}_{\perp}^{2}$ , the degree of depolarization [see the definition in (50.9)] is:

$$
\varrho = \cos^ {2} \Theta .
$$

[Source: The Classical Theory of Fields, §78, Problem 4, English PDF p. 230.]

---
