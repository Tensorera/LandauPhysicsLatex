## 题面

> [中文第 2 卷 · §39 · 第 2 题 · 原书 PDF 第 120 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s39-problems.tex) / [英文第 2 卷 · §39 · 第 2 题 · 原书 PDF 第 107 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s39-problems.tex)

求质点在库仑场 $U(r)=\alpha/r$ 中发生小偏角散射时的微分有效截面。

## 解答

### 解题思路

小偏角对应远距离掠过，可以先沿未偏转的直线积分横向库仑力，求偏角 $\chi$ 与碰撞参量 $\rho$ 的关系。再把入射束中以 $\rho$ 为半径的环带面积换算成散射立体角内的截面。

### 沿入射直线计算横向冲量

设 $v$ 和 $p$ 分别为质点在无穷远处的速率和动量大小。取入射方向为 $x$ 轴，令未受扰动的轨道为 $x=vt$、$y=\rho$，其中 $\rho$ 是入射直线到场中心的距离。沿这条直线，$r^2=\rho^2+v^2t^2$。库仑力为 $\alpha\boldsymbol r/r^3$，故横向力及其冲量为

$$
\begin{aligned}
F_y(t)&=\frac{\alpha\rho}{(\rho^2+v^2t^2)^{3/2}},\\
\Delta p_y&=\int_{-\infty}^{+\infty}F_y(t)\,\mathrm dt
=\frac{\alpha}{\rho v}\int_{-\infty}^{+\infty}
\frac{\mathrm ds}{(1+s^2)^{3/2}}
=\frac{2\alpha}{\rho v},
\end{aligned}
$$

其中 $s=vt/\rho$，积分的原函数为 $s/\sqrt{1+s^2}$。纵向力沿近似直线关于 $t$ 为奇函数，其一阶冲量为零。以正角度表示偏转大小，便有

$$
\chi\simeq\frac{|\Delta p_y|}{p}=\frac{2|\alpha|}{p v\rho}.
$$

### 从入射环带换算到散射立体角

微分有效截面等于单位时间散入给定立体角元的粒子数除以入射通量密度。中心场关于入射轴对称，落在碰撞参量环带内的粒子对应截面 $\mathrm d\sigma=2\pi\rho|\mathrm d\rho|$。积分过方位角后，散射立体角元为 $\mathrm d\Omega=2\pi\sin\chi\,\mathrm d\chi$。于是

$$
\frac{\mathrm d\sigma}{\mathrm d\Omega}
=\frac{\rho}{\sin\chi}\left|\frac{\mathrm d\rho}{\mathrm d\chi}\right|.
$$

这里需要绝对值，因为 $\chi$ 随 $\rho$ 增大而减小，而截面为正。代入 $\rho\simeq 2|\alpha|/(pv\chi)$，并用 $\sin\chi\simeq\chi$，得

$$
\boxed{
\frac{\mathrm d\sigma}{\mathrm d\Omega}\simeq
4\left(\frac{\alpha}{pv}\right)^2\frac{1}{\chi^4},
\qquad \chi\ll1.
}
$$

在非相对论极限，$p\simeq mv$，且入射动能 $K=mv^2/2$，系数化为 $\alpha^2/K^2$，与卢瑟福微分截面在小角度下的首项一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The effective cross section $d\sigma$ is the ratio of the number of particles scattered per second into a given element do of solid angle to the flux density of impinging particles (i.e., to the number of particles crossing one square centimeter, per second, of a surface perpendicular to the beam of particles).

Since the angle of deflection $\chi$ of the particle during its passage through the field is determined by the impact parameter $\varrho$ (i.e. the distance from the center to the line along which the particle would move in the absence of the field),

$$
d \sigma = 2 \pi \varrho d \varrho = 2 \pi \varrho \frac {d \varrho}{d \chi} d \chi = \varrho \frac {d \varrho}{d \chi} \frac {d o}{\sin \chi},
$$

where $do = 2\pi \sin \chi dx$ . The angle of deflection (for small angles) can be taken equal to the ratio of the change in momentum to its initial value. The change in momentum is equal to the time integral of the force acting on the charge, in the direction perpendicular to the direction of motion; it is approximately $(a/r^{2})/(q/r)$ . Thus we have

$$
\chi = \frac {1}{p} \int_ {- \mathbf {G}} ^ {- \infty} \frac {a \varrho d t}{(\varrho^ {2} + v ^ {2} t ^ {2}) ^ {3 / 2}} = \frac {2 a}{p \varrho v}
$$

(v is the velocity of the particles). From this we find the effective cross section for small $\chi$ :

$$
d \sigma = 4 \left(\frac {a}{p v}\right) ^ {2} \frac {d o}{\chi^ {4}}.
$$

In the nonrelativistic case, $p \cong mv$ , and the expression coincides with the one obtained from the Rutherford formula‡ for small $\chi$ .

[Source: The Classical Theory of Fields, §39, Problem 2, English PDF p. 107.]

---
