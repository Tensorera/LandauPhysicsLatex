## 题面

> [中文第 2 卷 · §17 · 第 1 题 · 原书 PDF 第 68 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s17-problems.tex) / [英文第 2 卷 · §17 · 第 1 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s17-problems.tex)

设粒子质量为 $m$、电荷为 $e$，在电场 $\mathbf E$ 和磁场 $\mathbf H$ 中以速度 $\mathbf v$ 运动。采用高斯单位制，用粒子的速度及电场强度和磁场强度表示它相对于惯性系时间 $t$ 的加速度 $\dot{\mathbf v}$。

## 解答

### 解题思路

洛伦兹力给出的是动量变化率。将动量写成能量与速度的乘积后求导，再用电场的做功率消去能量导数，就能单独解出加速度。

### 对相对论动量求导

记 $\mathcal E_{\mathrm{kin}}=\gamma mc^2$，其中 $\gamma=(1-v^2/c^2)^{-1/2}$。这里的 $\mathcal E_{\mathrm{kin}}$ 是包含静能的粒子能量。由相对论动量关系，
$$
\mathbf p=\frac{\mathcal E_{\mathrm{kin}}}{c^2}\mathbf v,\qquad
\frac{\mathrm d\mathbf p}{\mathrm dt}
=\frac{\mathcal E_{\mathrm{kin}}}{c^2}\dot{\mathbf v}
+\frac{\mathbf v}{c^2}\frac{\mathrm d\mathcal E_{\mathrm{kin}}}{\mathrm dt}.
$$
在高斯单位制中，
$$
\frac{\mathrm d\mathbf p}{\mathrm dt}
=e\left(\mathbf E+\frac{\mathbf v\times\mathbf H}{c}\right),\qquad
\frac{\mathrm d\mathcal E_{\mathrm{kin}}}{\mathrm dt}
=\mathbf v\cdot\frac{\mathrm d\mathbf p}{\mathrm dt}
=e\,\mathbf v\cdot\mathbf E.
$$
磁力与速度垂直，因此做功率里只有电场项。代入并解得
$$
\boxed{
\dot{\mathbf v}
=\frac{e}{m}\sqrt{1-\frac{v^2}{c^2}}
\left(
\mathbf E+\frac{\mathbf v\times\mathbf H}{c}
-\frac{\mathbf v(\mathbf v\cdot\mathbf E)}{c^2}
\right).
}
$$
例如，当电场沿速度方向时，磁力没有纵向分量，而括号中两个电场项使纵向加速度成为 $e\mathbf E/(m\gamma^3)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Substitute in the equation of motion (17.5) $\mathbf{p} = \mathbf{v}\mathcal{E}_{\mathrm{kin}} / c^2$ , and take the expression for $d\mathcal{E}_{\mathrm{kin}} / dt$ from (17.7). As a result, we get

$$
\dot {\mathbf {v}} = \frac {e}{m} \sqrt {1 - \frac {v ^ {2}}{c ^ {2}}} \left\{\mathbf {E} + \frac {1}{c} \mathbf {v} \times \mathbf {H} - \frac {1}{c ^ {2}} \mathbf {v} (\mathbf {v} \cdot \mathbf {E}) \right\}.
$$

[Source: The Classical Theory of Fields, §17, Problem 1, English PDF p. 61.]

---
