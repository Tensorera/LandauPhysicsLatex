## 题面

> [中文第 2 卷 · §77 · 第 2 题 · 原书 PDF 第 253 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s77-problems.tex) / [英文第 2 卷 · §77 · 第 2 题 · 原书 PDF 第 227 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s77-problems.tex)

求满足条件（77.4）时，向一切方向发出的总辐射能量的频谱。这里考虑极端相对论粒子在辐射过程中受到的偏转远小于典型辐射张角 $1/\gamma$，所以可取一条固定的速度方向。采用高斯单位制。

## 解答

### 解题思路

小偏转条件允许在辐射相位中用恒定的参考速度，于是各方向的频谱由加速度在相应频率 $\omega'$ 处的傅里叶分量决定。先在固定极角下对方位角平均，再用小角关系把极角积分换成 $\omega'$ 积分。

### 写出按方向分辨的频谱

以参考速度 $\boldsymbol v$ 的方向为极轴。记 $\boldsymbol\beta=\boldsymbol v/c$、$\eta=1-\beta^2$，观察方向为 $\boldsymbol n$，与极轴的夹角为 $\theta$。定义

$$
q=1-\boldsymbol n\cdot\boldsymbol\beta,\qquad
\omega'=\omega q,\qquad
\boldsymbol w_{\omega'}=\int_{-\infty}^{\infty}\boldsymbol w(t)e^{i\omega't}\,dt,
$$

其中 $\boldsymbol w(t)$ 是坐标加速度。远区辐射场的矢量因子为 $\boldsymbol n\times[(\boldsymbol n-\boldsymbol\beta)\times\boldsymbol w]/q^3$，而观察时间和粒子时间之间有 $dt_{\mathrm{obs}}=q\,dt$。按上述傅里叶约定，对正角频率 $\omega$，式（77.6）给出

$$
\frac{d\mathcal E}{d\omega\,d\Omega}
=\frac{e^2}{4\pi^2c^3q^4}
\left|\boldsymbol n\times
\bigl[(\boldsymbol n-\boldsymbol\beta)\times\boldsymbol w_{\omega'}\bigr]\right|^2.
$$

这里相位和几何因子均以固定的参考速度计算，加速度随时间的变化保留在 $\boldsymbol w_{\omega'}$ 中。纵、横加速度分别满足 $w_\parallel=\mathcal F_\parallel/(m\gamma^3)$ 和 $w_\perp=\mathcal F_\perp/(m\gamma)$。当纵向力和横向力量级相当，且横向辐射占主导时，可以取 $\boldsymbol\beta\cdot\boldsymbol w_{\omega'}=0$。若外力近乎纯纵向，则需在角谱式中保留纵向加速度。

### 积去方位角和极角

用三重积公式展开，并利用 $|\boldsymbol n-\boldsymbol\beta|^2-2q=-\eta$，得到

$$
\left|\boldsymbol n\times
[(\boldsymbol n-\boldsymbol\beta)\times\boldsymbol w_{\omega'}]\right|^2
=q^2|\boldsymbol w_{\omega'}|^2
-\eta|\boldsymbol n\cdot\boldsymbol w_{\omega'}|^2.
$$

对于固定的 $\theta$，对方位角 $\varphi$ 积分有

$$
\int_0^{2\pi}|\boldsymbol n\cdot\boldsymbol w_{\omega'}|^2\,d\varphi
=\pi\sin^2\theta\,|\boldsymbol w_{\omega'}|^2,
$$

因为横向两个分量的投影分别带有 $\cos\varphi$ 和 $\sin\varphi$，它们的交叉项积分为零。辐射主要集中在小角度内，此时

$$
q\simeq\frac{\eta+\theta^2}{2},
\qquad
\sin\theta\,d\theta\simeq\theta\,d\theta=\frac{d\omega'}{\omega}.
$$

因此，极角积分变为从 $\omega\eta/2$ 开始的频率积分。在小角近似下将上限延到无穷大，并用 $\theta^2=2\omega'/\omega-\eta$，有

$$
1-\frac{\eta\theta^2}{2q^2}
=1-\frac{\omega\eta}{\omega'}+\frac{\omega^2\eta^2}{2\omega'^2}.
$$

于是得到全角辐射能谱

$$
\boxed{
d\mathcal E_\omega=
\frac{e^2\omega\,d\omega}{2\pi c^3}
\int_{\omega\eta/2}^{\infty}
\frac{|\boldsymbol w_{\omega'}|^2}{\omega'^2}
\left[1-\frac{\omega\eta}{\omega'}
+\frac{\omega^2\eta^2}{2\omega'^2}\right]d\omega'.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Keeping in mind that the main role is played by the radiation at small angles to the direction of motion, we write:

$$
\omega^ {\prime} = \omega \left(1 - \frac {v}{c} \cos \theta\right) \cong \omega \left(1 - \frac {v}{c} + \frac {\theta^ {2}}{2}\right) \cong \frac {\omega}{2} \left(1 - \frac {v ^ {2}}{c ^ {2}} + \theta^ {2}\right).
$$

We replace the integration over angles $do = \sin \theta d\theta d\phi \cong \theta d\theta d\phi$ in (77.6) by an integration over $d\phi d\omega'/\omega$ . In writing out the square of the vector triple product in (77.6) it must be remembered that in the ultrarelativistic case the longitudinal component of the acceleration is small compared with the transverse component [in the ratio $1 - (v^2/c^2)$ ], and that in the present case we can, to sufficient accuracy, consider $\mathbf{w}$ and $\mathbf{v}$ to be mutually perpendicular. As a result, we find for the spectral distribution of the total radiation the following formula:

$$
d \mathcal {E} _ {\omega} = \frac {e ^ {2} \omega d \omega}{2 \pi c ^ {3}} \int_ {\frac {\omega}{2} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)} ^ {\infty} \frac {| \mathbf {w} _ {\omega^ {\prime}} | ^ {2}}{\omega^ {\prime 2}} \left[ 1 - \frac {\omega}{\omega^ {\prime}} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) + \frac {\omega^ {2}}{2 \omega^ {\prime 2}} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {2} \right] d \omega^ {\prime}.
$$

[Source: The Classical Theory of Fields, §77, Problem 2, English PDF p. 227.]

---
