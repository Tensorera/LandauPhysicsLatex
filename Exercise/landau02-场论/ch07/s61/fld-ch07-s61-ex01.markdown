## 题面

> [中文第 2 卷 · §61 · 第 1 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s61-problems.tex) / [英文第 2 卷 · §61 · 第 1 题 · 原书 PDF 第 167 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s61-problems.tex)

在不透明屏上开一条宽为 $2a$、两边平行的无限长狭缝。平面波垂直入射到屏上，求夫琅禾费衍射的角强度分布。

## 解答

### 解题思路

远场每个方向上的振幅由狭缝内各点带着各自的相位相加而成。沿缝方向没有孔径截断，因此只需沿缝宽对常振幅作傅里叶积分，再用入射到狭缝上的强度归一化。

### 远场振幅与角强度

按图13取屏面为 $yz$ 平面，$z$ 轴沿狭缝，$x$ 轴沿入射波的传播方向。屏面是入射波的一个波面，故在标准孔径近似下，透过狭缝的复振幅在 $-a<y<a$ 内可取为常量 $u_0$。沿 $z$ 方向的平移不变性要求出射波的波矢分量 $q_z=0$，衍射只发生在 $xy$ 平面内。

设衍射角 $\theta$ 自 $x$ 轴起算，$q=k\sin\theta$ 是出射波矢的 $y$ 分量，$k=\omega/c=2\pi/\lambda$。对应的远场振幅为

$$
u_q=u_0\int_{-a}^{a}\mathrm e^{-\mathrm{i}qy}\,\mathrm dy
=2u_0\frac{\sin(qa)}{q},
\qquad
u_{q=0}=2au_0.
$$

对无限长狭缝，将 $I_0$ 理解为沿缝单位长度上入射到开口内的总强度。由帕塞瓦尔等式，$\int |u_q|^2\,\mathrm dq/(2\pi)=2a|u_0|^2$，故近轴夫琅禾费公式的强度归一化为

$$
\mathrm dI=\frac{I_0}{2a}
\left|\frac{u_q}{u_0}\right|^2\frac{\mathrm dq}{2\pi}.
$$

在小角范围内取 $q\simeq k\theta$、$\mathrm dq\simeq k\,\mathrm d\theta$，得到

$$
\boxed{
\frac{\mathrm dI}{\mathrm d\theta}
=\frac{I_0ka}{\pi}
\left(\frac{\sin(ka\theta)}{ka\theta}\right)^2.
}
$$

### 中央亮纹与旁瓣

图14所示的中央峰在 $\theta=0$，由 $\sin v/v\to 1$ 可得峰值为 $I_0ka/\pi$。暗纹出现在 $\sin(qa)=0$ 的非零根处。在小角近似下，

$$
\theta_n\simeq\frac{n\pi}{ka}
=\frac{n\lambda}{2a},
\qquad n=\pm1,\pm2,\ldots
$$

因此中央亮纹在两个第一暗纹之间的角宽约为 $\lambda/a$。令 $v=ka\theta$，对 $(\sin v/v)^2$ 求导可知，非零旁瓣的峰位满足 $\tan v=v$，每两个相邻暗纹之间有一个旁瓣峰。峰高受 $1/v^2$ 的包络限制，随衍射角增大而迅速下降。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We choose the plane of the slit as the $yz$ plane, with the $z$ axis along the slit (Fig. 13 shows a section of the screen). For normally incident light, the plane of the slit is one of the wave surfaces, and we choose it as the surface of integration in (61.1). Since the slit is infinitely long, the light is deflected only in the $xy$ plane [since the integral (61.1) becomes zero for $q_z \neq 0$ ].

Therefore the field should be expanded only in the y coordinate:

$$
u _ {q} = u _ {0} \int_ {- a} ^ {a} e ^ {- t q y} d y = \frac {2 u _ {0}}{q} \sin q a.
$$

Fig. 13. [English PDF p. 168]

The intensity of the diffracted light in the angular range $d\theta$ is

$$
d I = \frac {I _ {0}}{2 a} \left| \frac {u _ {q}}{u _ {0}} \right| ^ {2} \frac {d q}{2 \pi} = \frac {I _ {0} \sin^ {2} k a \theta}{\pi a k \theta^ {2}} d \theta ,
$$

where $k = \omega/c$ , and $I_{0}$ is the total intensity of the light incident on the slit.

$dI/d\theta$ as a function of diffraction angle has the form shown in Fig. 14. As $\theta$ increases toward either side from $\theta=0$ , the intensity goes through a series of maxima with rapidly decreasing height. The successive maxima are separated by minima at the points $\theta=n\pi/ka$ (where $n$ is an integer); at the minima, the intensity falls to zero.

FIG. 14. [English PDF p. 168]

[Source: The Classical Theory of Fields, §61, Problem 1, English PDF pp. 167–168.]

---
