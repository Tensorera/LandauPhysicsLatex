## 题面

> [中文第 8 卷 · §98 · 第 1 题 · 原书 PDF 第 439 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s98-problems.tex) / [英文第 8 卷 · §98 · 第 1 题 · 原书 PDF 第 355 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s98-problems.tex)

光从真空入射到单轴晶体表面，表面垂直于晶体光轴。试求折射时非常光射线的方向。

## 解答

### 解题思路

分界面上的相位匹配给出折射波的切向波矢，代入非常波的波矢面即可求出法向波矢。再取波矢面的法线，求出能量沿哪个方向进入晶体。

### 折射波的波矢

取 $z$ 轴沿指入晶体的表面法线，入射面为 $xz$ 平面，入射角 $\vartheta$ 从法线量起。记 $\varepsilon_\parallel,\varepsilon_\perp$ 分别为沿光轴和垂直于光轴的主介电常数。对透明单轴晶体，两者均取正值。

记 $\mathbf n=c\mathbf k/\omega$。入射波在真空中满足 $|\mathbf n|=1$，而频率和切向波矢在界面两侧相同，因此晶体内有 $n_x=\sin\vartheta$、$n_y=0$。此时光轴沿 $z$，非常波的波矢面 (98.2) 为
$$
\frac{n_x^2+n_y^2}{\varepsilon_\parallel}
+\frac{n_z^2}{\varepsilon_\perp}=1.
$$
代入切向分量，并选取能流指入晶体的一支，
$$
n_z=\sqrt{\varepsilon_\perp
\left(1-\frac{\sin^2\vartheta}{\varepsilon_\parallel}\right)}.
$$

### 非常光射线的折射角

波矢面方程的梯度给出射线方向，
$$
\mathbf s\ \propto\
\left(\frac{n_x}{\varepsilon_\parallel},
      \frac{n_y}{\varepsilon_\parallel},
      \frac{n_z}{\varepsilon_\perp}\right).
$$
因此射线在入射面内。设 $\vartheta'$ 为射线与指入晶体的法线的夹角，则
$$
\tan\vartheta'
=\frac{s_x}{s_z}
=\frac{\varepsilon_\perp n_x}{\varepsilon_\parallel n_z}
=\frac{\sqrt{\varepsilon_\perp}\,\sin\vartheta}
{\sqrt{\varepsilon_\parallel(\varepsilon_\parallel-\sin^2\vartheta)}}.
$$
英文材料的末式把 $\sin\vartheta$ 放进了根号。由 $n_x=\sin\vartheta$ 直接代入可知，根号只作用于分子中的 $\varepsilon_\perp$。上式适用于 $\sin^2\vartheta<\varepsilon_\parallel$ 的传播支。等号时射线沿界面，更大时 $n_z$ 为虚数，晶体内产生倏逝波。各向同性极限 $\varepsilon_\parallel=\varepsilon_\perp=\varepsilon$ 给出 $\sin\vartheta'=\sin\vartheta/\sqrt{\varepsilon}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case the refracted ray lies in the plane of incidence, which we take as the $xz$ -plane, with the $z$ -axis normal to the surface. The $x$ -component of the wave vector $n_x = \sin \vartheta$ (9 being the angle of incidence) is continuous; the component $n_z$ for the refracted wave is found from (98.2):

$$
n _ {z} = \sqrt {\left(\varepsilon_ {\perp} - \frac {\varepsilon_ {\perp}}{\varepsilon_ {\parallel}} \sin^ {2} \vartheta\right)}.
$$

The direction of the refracted ray is given by (98.6):

$$
\tan \vartheta^ {\prime} = \frac {\varepsilon_ {\perp}}{\varepsilon_ {\parallel}} \frac {n _ {x}}{n _ {z}} = \frac {\sqrt {\varepsilon_ {\perp} \sin \vartheta}}{\sqrt {[ \varepsilon_ {\parallel} (\varepsilon_ {\parallel} - \sin^ {2} \vartheta) ]}},
$$

where $9'$ is the angle of refraction.

---
