## 题面

> [中文第 8 卷 · §41 · 第 2 题 · 原书 PDF 第 200 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s41-problems.tex) / [英文第 8 卷 · §41 · 第 2 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s41-problems.tex)

一个多晶铁磁体由具有单轴对称性的微晶组成。采用高斯单位制，把它置于强磁场 $H\gg 4\pi M$ 中，其中 $M$ 为微晶的饱和磁化强度。设微晶的易磁化轴在空间中等概率取向，求对微晶平均后的磁化强度。

## 解答

### 解题思路

强场使每个微晶的磁化方向只略微偏离场方向。先用各向异性力矩与外场力矩的平衡求出偏角，再对磁化在场方向上的投影作取向平均，保留偏角的平方项。

### 求单个微晶的偏角

记 $\theta$、$\psi$ 分别为微晶易磁化轴与 $\boldsymbol M$、$\boldsymbol H$ 的夹角，记有符号偏角为 $\vartheta=\theta-\psi$。平衡时 $\boldsymbol M$ 位于易轴与磁场张成的平面内。按单轴各向异性系数 $\beta$ 的约定，取与磁化方向有关的能量密度为

$$
f(\theta)=\frac{\beta M^2}{2}\sin^2\theta-MH\cos(\theta-\psi).
$$

由 $\partial f/\partial\theta=0$，

$$
\sin\vartheta=-\frac{\beta M}{H}\sin\theta\cos\theta.
$$

小角展开要求 $\beta M/H\ll1$，即磁场还须大于各向异性场的尺度。在这一精度下，可在右侧用 $\psi$ 代替 $\theta$，于是

$$
\vartheta=-\frac{\beta M}{H}\sin\psi\cos\psi
+O\left(\frac{\beta^2M^2}{H^2}\right).
$$

英文材料中的 $\sin\psi$ 若出现在平衡式左侧，会把易轴与场之间的一般夹角误作小偏角。外场能量对 $\theta$ 的导数给出的是 $\sin(\theta-\psi)$。

### 对随机易轴作平均

微晶取向关于磁场轴旋转对称，横向磁化平均为零。因此平均磁化沿 $\boldsymbol H$，大小为 $M\overline{\cos\vartheta}$。均匀取向时可用单位球面上的方向平均，令 $u=\cos\psi$，

$$
\overline{\sin^2\psi\cos^2\psi}
=\frac12\int_{-1}^1(1-u^2)u^2\,\mathrm du
=\frac{2}{15}.
$$

将它代入 $\cos\vartheta=1-\vartheta^2/2+\cdots$，得到

$$
\boxed{
\overline{\boldsymbol M}
=M\left[1-\frac{\beta^2M^2}{15H^2}
+O\left(\left|\frac{\beta M}{H}\right|^3\right)\right]
\frac{\boldsymbol H}{H}.
}
$$

因而饱和值与平均磁化大小之差的主项为 $\beta^2M^3/(15H^2)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a particular crystallite, let $\theta$ and $\psi$ be the angles between the direction of easy magnetization and, respectively, M and H. It is evident that, in a strong field, M and H will be in almost the same direction. i.e. the angle $g \cong \theta - \psi$ is small. Putting in (41.2) M: $\mathbf{H} = MH\cos (\theta - \psi)$ and equating to zero the derivative $\partial \Phi / \partial \theta$ , we have $\vartheta \cong \sin \psi = -(\beta M / H)\sin \theta\cos \theta$ . The average magnetization is clearly parallel to H, and is

$$
\overline {{M}} = M \overline {{\cos \vartheta}} = M (1 - \frac {1}{2} \vartheta^ {2}) = M \left(1 - \frac {\beta^ {2} M ^ {2}}{2 H ^ {2}} \overline {{\sin^ {2} \theta \cos^ {2} \theta}}\right).
$$

The bar denotes averaging over the crystallites. Assuming that all directions of the axis of easy magnetization of the crystallites are equally probable, we have

$$
\overline {{M}} = M \left(1 - \frac {\beta^ {2} M ^ {2}}{1 5 H ^ {2}}\right).
$$

Thus the mean magnetization approaches saturation in the manner $\overline{M} - M \propto 1 / H^2$ .

---
