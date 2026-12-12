## 题面

> [中文第 8 卷 · §101 · 第 2 题 · 原书 PDF 第 453 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex) / [英文第 8 卷 · §101 · 第 2 题 · 原书 PDF 第 367 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex)

光从真空入射到置于磁场中的各向同性物体表面。试求折射后各条射线的方向。

## 解答

### 解题思路

切向相位匹配先确定两支折射波共同的切向波矢。磁场使两个波矢面沿回转矢量方向发生相反的一阶位移，因此所求的射线方向要从各自波矢面的法线读出。

### 两条射线的方向余弦

记 $n_0$ 为无磁场时的折射率，$\mathbf g$ 为与磁场成正比的回转矢量。记 $\mathbf n=c\mathbf k/\omega$，以 $\sigma=\pm1$ 标记 (101.20) 的两个分支。在弱场一阶近似下，各波矢面满足
$$
f_\sigma(\mathbf n)=\mathbf n^2-n_0^2
+\sigma\frac{\mathbf n\cdot\mathbf g}{n_0}=0.
$$
其法线平行于 $\mathbf n+\sigma\mathbf g/(2n_0)$。配方可见，这个向量的模平方在一阶精度内等于 $n_0^2$，于是射线方向的单位矢量为
$$
\hat{\mathbf s}_\sigma=\frac{1}{n_0}
\left(\mathbf n+\sigma\frac{\mathbf g}{2n_0}\right)
\qquad\text{（保留磁场一阶项）}.
$$

取 $z$ 轴沿指入物体的法线，入射面为 $xz$ 平面，$+x$ 轴沿入射波矢的切向分量。设入射角为 $\theta$，折射射线的极角 $\theta'_\sigma$ 从 $+z$ 轴量起，方位角 $\varphi'_\sigma$ 从 $+x$ 轴向 $+y$ 轴量起。界面上的相位匹配给出 $n_x=\sin\theta$、$n_y=0$，所以
$$
\begin{aligned}
\sin\theta'_\sigma\cos\varphi'_\sigma
&=\frac{\sin\theta}{n_0}+\sigma\frac{g_x}{2n_0^2},\\
\sin\theta'_\sigma\sin\varphi'_\sigma
&=\sigma\frac{g_y}{2n_0^2}.
\end{aligned}
$$
有传播折射波时，取指入介质的法向分量即可确定射线。若 $g_y\ne0$，两条射线分别偏向入射面的两侧。若 $\sin\theta\gg|\mathbf g|/(2n_0)$，方位角很小，展开得
$$
\varphi'_\sigma\simeq\sigma\frac{g_y}{2n_0\sin\theta},
\qquad
\sin\theta'_\sigma\simeq\frac{\sin\theta}{n_0}
+\sigma\frac{g_x}{2n_0^2}.
$$

### 垂直入射与横向磁场

垂直入射时，选 $xz$ 平面包含 $\mathbf g$，于是 $g_y=0$，且两支均有 $n_x=n_y=0$。用从 $+z$ 向 $+x$ 量取的带符号偏折角 $\beta_\sigma$ 表示射线方向，则
$$
\beta_\sigma\simeq\sin\beta_\sigma
=\sigma\frac{g_x}{2n_0^2}.
$$
若用非负极角，两条有偏折的射线具有相同的极角，方位角分别为 $0$ 和 $\pi$。当 $g_x=0$ 而 $g_z\ne0$ 时，一阶结果是两条射线都沿法线。

中英材料末句的下标有出入。这里检验近似是否成立的是 $\mathbf n\cdot\mathbf g$，垂直入射时它等于 $n_zg_z$。因此，恰好 $g_z=0$ 时，两支波的线性劈裂消失，不能继续用上面的两张一阶波矢面求其法线。须保留二阶磁场效应来判定分支。对于局域介电模型，波矢面在 $\mathbf n\to-\mathbf n$ 下不变，且绕 $\mathbf g$ 轴对称。若计入高阶项后两支均为光滑的非简并分支，则各自的色散方程对 $\mathbf n\cdot\mathbf g$ 为偶函数，在 $\mathbf n\perp\mathbf g$ 处的法线沿 $\mathbf n$，此时垂直入射的射线沿表面法线。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The direction of the ray vector s is given by the normal to the wave-vector surface. Differentiating the left-hand side of equation (101.20) with respect to the components of the vector n, we find that s is proportional to $n \pm g/2n_{0}$ . The square of the latter expression is $n_{0}^{2}$ , and so the unit vector in the direction of the ray is given by

$$
\frac {\mathbf {s}}{s} = \frac {1}{n _ {0}} \left(\mathbf {n} \pm \frac {1}{2 n _ {0}} \mathbf {g}\right).\tag{1}
$$

Let the angle of incidence be $\theta$ . The refracted rays do not in general lie in the plane of incidence, and their directions are given by the angle $\theta'$ to the normal to the surface and the azimuth $\phi'$ measured from the plane of incidence. We take the latter as the xz-plane, with the z-axis perpendicular to the surface. The components $n_{x}$ and $n_{y}$ of the wave vector are unaltered by refraction. In the incident ray they are $n_{x} = \sin \theta$ , $n_{y} = 0$ . Substituting these values in (1), we find the x and y components of the unit vector s/s, which give immediately the directions of the refracted rays:

<!-- Source PDF p. 368 -->

$$
\sin \theta^ {\prime} \cos \phi^ {\prime} = \frac {1}{n _ {0}} \sin \theta \pm \frac {1}{2 n _ {0} ^ {2}} g _ {x},
$$

$$
\sin \theta^ {\prime} \sin \phi^ {\prime} = \pm \frac {1}{2 n _ {0} ^ {2}} g _ {y}
$$

When the angle of incidence is not small, the azimuth $\phi'$ is small, and we can write

$$
\phi^ {\prime} = \pm g _ {y} / 2 n _ {0} \sin \theta ,
$$

$$
\sin \theta^ {\prime} = \frac {\sin \theta}{n _ {0}} \pm \frac {g _ {x}}{2 n _ {0} ^ {2}}.
$$

For normal incidence $(\theta = 0)$ we take the $xz$ -plane through the vector $\mathbf{g}$ ; then $\phi' = 0$ , and $\theta' \cong \sin \theta' = \pm g_x / 2n_0^2$ . Although this formula does not involve $g_x$ , it is not valid if $g_x = 0$ , since the approximation linear in the field is inadequate when $\mathbf{n}$ and $\mathbf{g}$ are perpendicular.

---
