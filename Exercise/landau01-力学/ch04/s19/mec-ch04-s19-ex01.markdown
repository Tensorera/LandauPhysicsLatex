## 题面

> [中文第 1 卷 · §19 · 第 1 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s19-problems.tex) / [英文第 1 卷 · §19 · 第 1 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s19-problems.tex)

求质点在排斥势场 $U(r)=\alpha/r^2$ 中散射的有效截面，其中 $\alpha>0$。

## 解答

### 解题思路

这里的排斥势和离心势有相同的径向幂次，因此可以把两项合并，直接算出轨道的角度积分。再解出 $\rho^2(\chi)$，对它求导便得到单位立体角的截面。

### 偏转角与瞄准距离

设质点质量为 $m$，无穷远处速率为 $v_\infty$，瞄准距离为 $\rho$。由能量和角动量守恒，

$$
\dot r^2=v_\infty^2\left(1-\frac{B^2}{r^2}\right),
\qquad
r^2\dot\varphi=\rho v_\infty,\qquad
B^2=\rho^2+\frac{2\alpha}{mv_\infty^2}.
$$

最近距离是 $B$。从该点到无穷远的方位角增量可用 $u=B/r$ 求出，

$$
\varphi_0=\int_B^\infty
\frac{\rho\,\mathrm dr}{r^2\sqrt{1-B^2/r^2}}
=\frac{\rho}{B}\int_0^1\frac{\mathrm du}{\sqrt{1-u^2}}
=\frac{\pi\rho}{2B}.
$$

所以

$$
\chi=\pi-2\varphi_0
=\pi\left(1-\frac{1}{\sqrt{1+2\alpha/(m\rho^2v_\infty^2)}}\right).
$$

### 微分截面

令 $C=2\alpha/(mv_\infty^2)$。由 $(\pi-\chi)^2/\pi^2=\rho^2/(\rho^2+C)$，反解并求导，

$$
\rho^2=C\frac{(\pi-\chi)^2}{\chi(2\pi-\chi)},
\qquad
\frac{\mathrm d\rho^2}{\mathrm d\chi}
=-\frac{2C\pi^2(\pi-\chi)}{\chi^2(2\pi-\chi)^2}.
$$

利用 $\mathrm d\sigma=\pi|\mathrm d(\rho^2)|$ 和 $\mathrm d\Omega=2\pi\sin\chi\,\mathrm d\chi$，得到

$$
\mathrm d\sigma
=\frac{2\pi^2\alpha}{mv_\infty^2}
\frac{\pi-\chi}{\chi^2(2\pi-\chi)^2}
\frac{\mathrm d\Omega}{\sin\chi},
\qquad 0<\chi<\pi.
$$

$\chi\to\pi$ 时，$(\pi-\chi)/\sin\chi$ 趋于 $1$，截面密度有限。$\chi\to0$ 对应 $\rho\to\infty$，因此把任意小的非零偏转也计入时，总截面发散。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The angle of deflection is

$$
\chi = \pi \bigg [ 1 - \frac {1}{\sqrt {\{1 + 2 \alpha^ {\prime} m _ {p} ^ {2} v _ {x} ^ {2} \}}} \bigg ].
$$

The effective cross-section is

$$
\mathrm{d} \sigma = \frac {2 \pi^ {2} x}{m v _ {x} ^ {2}} \cdot \frac {\pi - \chi}{\chi^ {2} (2 \pi - \chi) ^ {2}} \cdot \frac {\mathrm{d} o}{\sin \chi}.
$$

[Source: Mechanics, §19, Problem 1, English PDF p. 81.]

---
