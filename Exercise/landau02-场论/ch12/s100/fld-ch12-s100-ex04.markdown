## 题面

> [中文第 2 卷 · §100 · 第 4 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s100-problems.tex) / [英文第 2 卷 · §97 · 第 3 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s97-problems.tex)

将史瓦西间隔（100.14）变换到这样的坐标中，使空间距离元具有共形欧几里得形式，即 $\mathrm dl^2$ 等于欧氏空间距离元平方乘以一个随位置变化的正因子。原线元为

$$
\mathrm ds^2=
\left(1-\frac{r_{\mathrm g}}r\right)c^2\mathrm dt^2
-\frac{\mathrm dr^2}{1-r_{\mathrm g}/r}
-r^2\left(\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2\right).
$$

## 解答

### 解题思路

保留时间和两个角坐标，只把面积半径 $r$ 换成新的径向坐标 $\rho$。角向项先确定共形因子，再要求径向项乘上同一个因子，即可得到 $r$ 与 $\rho$ 的微分关系。

### 求各向同性径向坐标

记 $\mathrm d\Omega_2^2=\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2$，目标形式为

$$
\mathrm dl^2=A(\rho)\left(\mathrm d\rho^2+\rho^2\mathrm d\Omega_2^2\right).
$$

角向系数给出 $A=r^2/\rho^2$。比较径向系数，并取在无穷远处随 $r$ 增大的 $\rho$，得到

$$
\frac{\mathrm d\rho}{\rho}
=\frac{\mathrm dr}{r\sqrt{1-r_{\mathrm g}/r}}
=\frac{\mathrm dr}{\sqrt{r(r-r_{\mathrm g})}}.
$$

右侧等于 $2\,\mathrm d\ln(\sqrt r+\sqrt{r-r_{\mathrm g}})$。选定归一化 $\rho/r\to1$，可得

$$
\rho=\frac14\left(\sqrt r+\sqrt{r-r_{\mathrm g}}\right)^2,
\qquad
\boxed{r=\rho\left(1+\frac{r_{\mathrm g}}{4\rho}\right)^2.}
$$

这个外区坐标支的范围是 $\rho>r_{\mathrm g}/4$。

### 变换后的时空间隔

令 $u=r_{\mathrm g}/(4\rho)$，则

$$
1-\frac{r_{\mathrm g}}r=\frac{(1-u)^2}{(1+u)^2},
\qquad
\frac{\mathrm dr}{\mathrm d\rho}=1-u^2.
$$

代入原线元，得到

$$
\boxed{
\mathrm ds^2=
\left(\frac{1-u}{1+u}\right)^2c^2\mathrm dt^2
-(1+u)^4\left(\mathrm d\rho^2+\rho^2\mathrm d\Omega_2^2\right).
}
$$

$\rho,\theta,\varphi$ 称为各向同性球坐标。也可引入各向同性笛卡儿坐标 $x=\rho\sin\theta\cos\varphi$、$y=\rho\sin\theta\sin\varphi$、$z=\rho\cos\theta$，此时空间部分为 $(1+u)^4(\mathrm dx^2+\mathrm dy^2+\mathrm dz^2)$。在 $\rho\gg r_{\mathrm g}$ 处保留一阶项，得到

$$
\mathrm ds^2\simeq
\left(1-\frac{r_{\mathrm g}}{\rho}\right)c^2\mathrm dt^2
-\left(1+\frac{r_{\mathrm g}}{\rho}\right)
(\mathrm dx^2+\mathrm dy^2+\mathrm dz^2).
$$

由于 $r=\rho+r_{\mathrm g}/2+O(r_{\mathrm g}^2/\rho)$，英文材料在一阶系数中使用 $r$，与这里使用 $\rho$ 的差异从二阶才开始。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Setting

$$
r = \left(1 + \frac {r _ {g}}{4 \rho}\right) ^ {2} \rho ,
$$

we get from (97.14)

$$
d s ^ {2} = \binom {1 - \frac {r _ {g}}{4 \rho}} {\frac {}{1 + \frac {r _ {g}}{4 \rho}}} ^ {2} c ^ {2} d t ^ {2} - \left(1 + \frac {r _ {g}}{4 \rho}\right) ^ {4} (d \rho^ {2} + \rho^ {2} d \theta^ {2} + \rho^ {2} \sin^ {2} \theta d \varphi^ {2}).
$$

The coordinates $\rho, \theta, \varphi$ are called isotropic spherical coordinates; instead of them we can also introduce isotropic cartesian coordinates $x, y, z$ . In particular, at large distances $(\rho \gg r_g)$ we have approximately:

$$
d s ^ {2} = \left(1 - \frac {r _ {g}}{r}\right) c ^ {2} d t ^ {2} - \left(1 + \frac {r _ {g}}{r}\right) (d x ^ {2} + d y ^ {2} + d z ^ {2}).
$$

[Source: The Classical Theory of Fields, §97, Problem 3, English PDF p. 299.]

---
