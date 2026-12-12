## 题面

> [中文第 8 卷 · §98 · 第 2 题 · 原书 PDF 第 439 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s98-problems.tex) / [英文第 8 卷 · §98 · 第 2 题 · 原书 PDF 第 355 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s98-problems.tex)

光垂直入射到单轴晶体表面，晶体光轴可取任意方向。试求折射的非常光射线的方向。

## 解答

### 解题思路

垂直入射使折射波的切向波矢为零。把非常波的波矢面写成含光轴单位矢量的形式，在这个法向波矢处取梯度，就能求出射线的切向偏折。

### 光轴与表面法线确定射线所在的平面

取 $z$ 轴沿指入晶体的表面法线，$xz$ 平面包含光轴。选光轴单位矢量为 $\mathbf l=(\sin\alpha,0,\cos\alpha)$，其中 $\alpha$ 是所选光轴方向与 $+z$ 轴的夹角。记 $\varepsilon_\parallel,\varepsilon_\perp$ 为沿光轴和垂直于光轴的主介电常数，$\mathbf n=c\mathbf k/\omega$。非常波的波矢面为
$$
\frac{\mathbf n^2-(\mathbf n\cdot\mathbf l)^2}{\varepsilon_\parallel}
+\frac{(\mathbf n\cdot\mathbf l)^2}{\varepsilon_\perp}=1.
$$
对 $\mathbf n$ 求梯度并略去公共因子 $2$，得到
$$
\mathbf s\ \propto\
\frac{\mathbf n}{\varepsilon_\parallel}
+(\mathbf n\cdot\mathbf l)\mathbf l
\left(\frac{1}{\varepsilon_\perp}-\frac{1}{\varepsilon_\parallel}\right).
$$
界面上的相位匹配给出 $\mathbf n=n_z\hat{\mathbf z}$。将其代入，略去各分量共有的因子 $n_z$，
$$
(s_x,s_y,s_z)\ \propto\
\left(
\cos\alpha\sin\alpha
\left(\frac{1}{\varepsilon_\perp}-\frac{1}{\varepsilon_\parallel}\right),
\ 0,\
\frac{\sin^2\alpha}{\varepsilon_\parallel}
+\frac{\cos^2\alpha}{\varepsilon_\perp}
\right).
$$
中文材料中 $s_x$ 式内的 $\varkappa_\parallel$ 即为这里的 $\varepsilon_\parallel$。

### 带符号的射线偏折角

设 $\vartheta'$ 从 $+z$ 轴向 $+x$ 轴量为正。将 $s_x/s_z$ 的分子和分母同乘 $2\varepsilon_\parallel\varepsilon_\perp$，得
$$
\tan\vartheta'
=\frac{(\varepsilon_\parallel-\varepsilon_\perp)\sin 2\alpha}
{\varepsilon_\parallel+\varepsilon_\perp+
(\varepsilon_\parallel-\varepsilon_\perp)\cos 2\alpha}.
$$
在 $0<\alpha<\pi/2$ 且两个主介电常数均为正时，$\varepsilon_\parallel>\varepsilon_\perp$ 给出朝 $+x$ 的偏折，$\varepsilon_\parallel<\varepsilon_\perp$ 给出朝 $-x$ 的偏折。光轴平行或垂直于表面法线时，切向分量为零，射线沿法线传播。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The refracted ray lies in the $xz$ -plane, which passes through the normal to the surface (the $z$ -axis) and the optical axis. Let $\alpha$ be the angle between these axes. The ray vector $s$ , whose components are proportional to the derivatives of the left-hand side of equation (98.2) with respect to the corresponding components of $n$ , is proportional to

$$
\frac {\mathbf {n}}{\varepsilon_ {\parallel}} + (\mathbf {n} \cdot \mathbf {1}) \mathbf {1} \left(\frac {1}{\varepsilon_ {\perp}} - \frac {1}{\varepsilon_ {\parallel}}\right),
$$

where 1 is a unit vector in the direction of the optical axis. In the present case the wave vector n is in the z-direction, so that

$$
s _ {x} \propto \cos \alpha \sin \alpha \left(\frac {1}{\varepsilon_ {\perp}} - \frac {1}{\varepsilon_ {\parallel}}\right), \quad s _ {z} \propto \frac {\sin^ {2} \alpha}{\varepsilon_ {\parallel}} + \frac {\cos^ {2} \alpha}{\varepsilon_ {\perp}}.
$$

Hence we find

$$
\tan \vartheta^ {\prime} = \frac {s _ {x}}{s _ {z}} = \frac {(\varepsilon_ {\parallel} - \varepsilon_ {\perp}) \sin 2 \alpha}{\varepsilon_ {\parallel} + \varepsilon_ {\perp} + (\varepsilon_ {\parallel} - \varepsilon_ {\perp}) \cos 2 \alpha}.
$$

---
