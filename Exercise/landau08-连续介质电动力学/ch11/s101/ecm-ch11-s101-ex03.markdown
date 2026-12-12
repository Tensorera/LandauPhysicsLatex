## 题面

> [中文第 8 卷 · §101 · 第 3 题 · 原书 PDF 第 454 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex) / [英文第 8 卷 · §101 · 第 3 题 · 原书 PDF 第 368 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex)

线偏振光从真空垂直入射到因磁场而变为各向异性的物体表面。试求反射光的偏振。

## 解答

### 解题思路

把入射线偏振分解为两个旋向相反的圆偏振分量。磁场使这两个分量有不同的折射率和反射系数，重新叠加后，由两个正交电场分量的振幅与相位差即可确定偏振椭圆。

### 求两个圆偏振分量的反射系数

采用高斯单位制，令 $\mu=1$，取时间因子 $e^{-\mathrm i\omega t}$。界面为 $xy$ 平面，入射波沿 $+z$，入射电场沿 $+x$。对沿 $+z$ 传播的折射波，由 $\mathbf H=n\hat{\mathbf z}\times\mathbf E$ 得
$$
H_x=-nE_y,\qquad H_y=nE_x,\qquad H_z=0.
$$
折射波满足 $D_z=0$，但在各向异性介质中可以有 $E_z\ne0$。英文材料中相关场分量的下标有误，上述关系由麦克斯韦方程直接确定。

对单个折射本征偏振，设入射、反射和透射电场的切向复振幅分别为 $a,b,t$。反射波沿 $-z$，故其磁场与电场的关系多一个负号。切向电场、磁场连续分别给出
$$
a+b=t,\qquad a-b=nt,\qquad
r(n)=\frac{b}{a}=\frac{1-n}{1+n}.
$$
在弱磁场一阶近似下，两个本征偏振的切向电场沿 $\hat{\mathbf x}\mp\mathrm i\hat{\mathbf y}$。记 $n_0$ 为无磁场时的折射率，$g_z=g\cos\theta$ 为回转矢量沿入射方向的分量，$\theta$ 是 $\mathbf g$ 与入射方向的夹角。采用 $\mathbf D=n_0^2\mathbf E+\mathrm i\mathbf E\times\mathbf g$ 的约定，$\mathrm i\mathbf E\times g_z\hat{\mathbf z}$ 在这两个切向偏振上的本征值分别为 $\pm g_z$，因此
$$
n_\pm^2=n_0^2\pm g_z+O(g^2),\qquad
n_\pm=n_0\pm\frac{g_z}{2n_0}+O(g^2).
$$
这里 $g=|\mathbf g|$，横向的 $\mathbf g$ 分量可在线性阶产生 $E_z$，它对切向本征方程的反馈从二阶开始。

### 合成反射光并确定椭圆轴

入射振幅为 $E_0\hat{\mathbf x}$，两个圆偏振分量各有 $x$ 振幅 $E_0/2$。记 $r_\pm=r(n_\pm)$，则反射场为
$$
E_{1x}=\frac{E_0}{2}(r_++r_-),\qquad
E_{1y}=\frac{\mathrm iE_0}{2}(r_--r_+).
$$
用 $r'(n)=-2/(1+n)^2$ 展开，得
$$
E_{1x}\simeq E_0\frac{1-n_0}{1+n_0},\qquad
E_{1y}\simeq \mathrm iE_0\frac{g_z}{n_0(1+n_0)^2}.
$$
对透明介质，$n_0$ 和 $g_z$ 为实数。取 $E_0$ 为实数并固定观察位置，两分量分别随 $\cos\omega t$ 和 $\sin\omega t$ 变化，其带符号系数由上式给出。因此一般得到椭圆偏振，主轴为 $x,y$ 轴，旋向随 $g_z$ 反号而反转。在固定 $n_0\ne1$ 的通常弱场极限下，长轴沿入射偏振方向 $x$，短轴与长轴之比为
$$
\frac{b_{\mathrm{短}}}{a_{\mathrm{长}}}
\simeq\frac{|g\cos\theta|}{n_0|n_0^2-1|}.
$$
轴长之比取非负值。若 $n_0$ 很接近 $1$，应直接比较两个振幅的大小来判断长轴。特别在 $n_0=1$、$g_z\ne0$ 时，首个非零反射项沿 $y$ 线偏振。若 $g_z=0$，则到一阶没有交叉偏振分量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For normal incidence the direction of the wave vector is unaltered by the passage of the wave into the medium. In all three waves (incident, refracted and reflected) the vectors H are therefore parallel to the surface (the xy-plane). The electric vector E in the incident and reflected waves is also parallel to the xy-plane; in the refracted wave $E_{x} \neq 0$ , but the relation between the x and y components of E and H is the same as in an isotropic body ( $H_{z} = -nE_{x}, H_{y} = nE_{y}$ ). If the polarization of the incident wave is same as that of one of the two types of wave which can be propagated in the anisotropic (refracting) medium concerned, with the given direction of n, then there is only one refracted wave, which has this polarization. The problem is then formally identical with that of reflection from an isotropic body, and the fields $E_{z}$ and $E_{x}$ in the reflected and incident waves are related by

$$
\mathbf {E} _ {1} = (1 - n) \mathbf {E} _ {0} / (1 + n),\tag{1}
$$

where n is the refractive index corresponding to this polarization.

The linear polarization can be regarded as resulting from the superposition of two circular polarizations with opposite directions of rotation. If $\mathbf{E}_{0}$ in the incident wave is in the $x$-direction, we put $\mathbf{E}_{0} = \mathbf{E}_{0}^{+} + \mathbf{E}_{0}^{-}$ , where ${E_{0}^{+}}_{x} = i{E_{0}^{+}}_{y} = \frac{1}{2}E_{0}, {E_{0}^{-}}_{x} = -i{E_{0}^{-}}_{y} = \frac{1}{2}E_{0}$ . Using formula (1) for each wave, with $n_{\pm}$ given by (101.19), we obtain

$$
E _ {1 x} = \frac {1}{2} E _ {0} \left[ \frac {1 - n _ {+}}{1 + n _ {+}} + \frac {1 - n _ {-}}{1 + n _ {-}} \right] \cong E _ {0} \frac {1 - n _ {0}}{1 + n _ {0}},
$$

$$
E _ {1 y} = \frac {1}{2} i E _ {0} \left[ \frac {1 - n _ {-}}{1 + n _ {-}} - \frac {1 - n _ {+}}{1 + n _ {+}} \right] \cong i E _ {0} \frac {g \cos \theta}{n _ {0} (1 + n _ {0}) ^ {2}},
$$

where $\theta$ is the angle between the direction of incidence and the vector g. Hence we see that the reflected wave is elliptically polarized, the major axis of the ellipse being in the x-direction, and the ratio of the minor and major axes being $(g\cos\theta)/n_{0}(n_{0}^{2}-1)$ .

---
