## 题面

> [中文第 2 卷 · §61 · 第 3 题 · 原书 PDF 第 190 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s61-problems.tex) / [英文第 2 卷 · §61 · 第 3 题 · 原书 PDF 第 169 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s61-problems.tex)

一束单色平面光波垂直入射到半径为 $a$ 的圆孔上。求夫琅禾费衍射光强随方向的分布。

## 解答

### 解题思路

取观察方向的横向波矢为孔面内的极角起点。固定半径后，绕圆周的相位积分就是零阶贝塞耳函数，再沿半径积分即可得到远场振幅。

### 圆孔的远场振幅

取圆孔中心为原点，$z$ 轴沿入射方向。记 $k=\omega/c$，$\theta$ 为观察方向与 $z$ 轴的夹角，$\boldsymbol q$ 为观察波矢在孔面内的投影，故 $q=|\boldsymbol q|=k\sin\theta\simeq k\theta$。圆孔的轴对称性使强度只依赖于 $q$ 的大小。对每个给定的 $\boldsymbol q$，从它的方向量起孔面上的极角 $\varphi$，则 $\boldsymbol q\cdot\boldsymbol r_\perp=qr\cos\varphi$。

以 $u_0$ 表示孔内均匀的入射振幅，远场的傅里叶振幅为

$$
u_q=u_0\int_0^a r\,\mathrm{d}r
\int_0^{2\pi}e^{-iqr\cos\varphi}\,\mathrm{d}\varphi
=2\pi u_0\int_0^a J_0(qr)\,r\,\mathrm{d}r.
$$

这里用了 $J_0(s)=\frac{1}{2\pi}\int_0^{2\pi}e^{-is\cos\varphi}\,\mathrm{d}\varphi$。再用 $\frac{\mathrm{d}}{\mathrm{d}s}[sJ_1(s)]=sJ_0(s)$，得到

$$
u_q
=\frac{2\pi u_0}{q^2}\int_0^{qa}sJ_0(s)\,\mathrm{d}s
=\frac{2\pi u_0a}{q}J_1(qa).
$$

在 $q=0$ 处，利用 $J_1(s)\sim s/2$，可得 $u_{q=0}=\pi a^2u_0$，恰为孔面各点同相叠加的结果。

### 单位立体角内的光强

设 $I_0$ 为入射到圆孔上的总光强。入射光强面密度为 $I_0/(\pi a^2)$。在小角夫琅禾费近似下，横向波矢面积元与立体角元满足 $\mathrm{d}^2q\simeq k^2\mathrm{d}\Omega$。因此

$$
\mathrm{d}I
=\frac{I_0}{\pi a^2}\left|\frac{u_q}{u_0}\right|^2
\frac{\mathrm{d}^2q}{(2\pi)^2}
=I_0\frac{J_1^2(ak\theta)}{\pi\theta^2}\,\mathrm{d}\Omega.
$$

也可以用轴上强度归一化，把分布写成

$$
\frac{\mathrm{d}I}{\mathrm{d}\Omega}
=\frac{I_0(ka)^2}{4\pi}
\left[\frac{2J_1(ka\theta)}{ka\theta}\right]^2.
$$

方括号内的因子在轴上取极限值 $1$。各条暗环对应 $J_1(ka\theta)$ 的正零点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We introduce cylindrical coordinates z, r, $\phi$ with the z axis passing through the center of the aperture and perpendicular to its plane. It is obvious that the diffraction is symmetric about the z axis, so that the vector q has only a radial component $q_{r} = q = k\theta$ . Measuring the angle $\phi$ from the direction q, and integrating in (61.1) over the plane of the aperture, we find:

$$
u _ {q} = u _ {0} \int_ {0} ^ {a} \int_ {0} ^ {2 \pi} e ^ {- i q r \cos \phi} r d \phi d r = 2 \pi u _ {0} \int_ {0} ^ {a} J _ {0} (q r) r d r,
$$

where $J_0$ is the zero'th order Bessel function. Using the well-known formula

$$
\int_ {0} ^ {a} J _ {0} (q r) r d r = \frac {a}{q} J _ {1} (a q),
$$

we then have

$$
u _ {q} = 2 \pi \frac {u _ {0} a}{q} J _ {1} (a q),
$$

and according to (61.4) we obtain for the intensity of the light diffracted into the element of solid angle $do$ :

$$
d I = I _ {0} \frac {J _ {1} ^ {2} (a k \theta)}{\pi \theta^ {2}} d o,
$$

where $I_{0}$ is the total intensity of the light incident on the aperture.

[Source: The Classical Theory of Fields, §61, Problem 3, English PDF p. 169.]

---
