## 题面

> [中文第 6 卷 · §52 · 第 3 题 · 原书 PDF 第 244 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex) / [英文第 6 卷 · §52 · 第 3 题 · 原书 PDF 第 220 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex)

边长为 $a$ 的均匀立方体具有常量热扩散率 $\chi$。分别求下列两种表面条件下，立方体内温度趋于均匀的特征时间。

(a) 六个面均维持在温度 $T=0$。

(b) 六个面均绝热。

## 解答

### 解题思路

把温度场分成按指数衰减的空间模态，均匀化时间由衰减最慢的非均匀部分决定。立方体的三个坐标方向可以分别满足边界条件，因此只需找出三方向允许的最小波数组合。

### (a) 表面维持零温

以立方体的一个顶点为原点，三个坐标沿棱取值于 $[0,a]$。热方程 $\partial_tT=\chi\Delta T$ 的模态 $T=\Phi e^{-\lambda t}$ 满足

$$
-\Delta\Phi=\frac{\lambda}{\chi}\Phi.
$$

每个坐标方向的两个端面均要求 $\Phi=0$，所以分离变量后的因子为 $\sin(n\pi x/a)$ 及其在 $y,z$ 方向的对应形式，三个指标都从 $1$ 起。于是

$$
\lambda_{n_x,n_y,n_z}
=\frac{\chi\pi^2}{a^2}(n_x^2+n_y^2+n_z^2).
$$

最小值来自 $(n_x,n_y,n_z)=(1,1,1)$，空间模态为 $\sin(\pi x/a)\sin(\pi y/a)\sin(\pi z/a)$。温度趋于均匀的零温，最慢衰减的特征时间为

$$
\boxed{\tau_a=\frac{a^2}{3\pi^2\chi}.}
$$

### (b) 表面绝热

绝热条件为 $\partial\Phi/\partial n=0$，因此各方向的因子改为 $\cos(n\pi x/a)$ 等，三个指标现在可取 $0$。衰减率仍为 $\chi\pi^2(n_x^2+n_y^2+n_z^2)/a^2$。

全零指标对应空间常数。由零边界热流可知，空间平均温度守恒，这个常数模态就是最终的均匀温度。最小的正衰减率来自某一方向的指标为 $1$、另外两方向的指标为 $0$。三种模态分别为 $\cos(\pi x/a)$、$\cos(\pi y/a)$ 和 $\cos(\pi z/a)$，故

$$
\boxed{\tau_b=\frac{a^2}{\pi^2\chi}.}
$$

这里的特征时间是最慢模态减小到初始振幅的 $e^{-1}$ 所需的时间。若某个初始温度场在该模态上的投影为零，其温差会由更快的模态决定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In case (a) the smallest value of $\lambda$ is given by the following solution of equation (52.16):

$$
T _ {1} = \sin (\pi x / a) \sin (\pi y / a) \sin (\pi z / a)
$$

(the origin being at one corner of the cube), when $\tau = 1 / \lambda_1 = a^2 /3\pi^2\chi$ : In case (b) we have $T_{1} = \cos (\pi x / a)$ (or the same function of $y$ or $z$ ), when $\tau = a^2 /\pi^2\chi$ .

---
