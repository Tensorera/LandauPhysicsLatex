## 题面

> [中文第 7 卷 · §10 · 第 1 题 · 原书 PDF 第 55 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s10-problems.tex)

取 $x$ 轴沿六方晶体的六重轴，$y,z$ 轴取在与六重轴垂直的平面内。试用直角坐标 $x,y,z$ 中的弹性模量 $\lambda_{iklm}$ 表示晶体的弹性能密度。

## 解答

### 解题思路

绕 $x$ 轴转动晶体时，轴向应变、横截面内的面积应变、横截面内的形状改变和含 $x$ 指标的剪切应变有不同的变换规律。先按这些规律找出允许的二次项，再用弹性模量确定各项系数。

### 用六重旋转对称性确定二次型

记 $u_{ik}=u_{ki}$ 为小应变张量。弹性能密度为

$$
F=\frac12\lambda_{iklm}u_{ik}u_{lm},
$$

其中重复指标求和。把六个独立的应变分量分为

$$
u_{xx},\qquad t=u_{yy}+u_{zz},\qquad
\mathbf d=(u_{yy}-u_{zz},\,2u_{yz}),\qquad
\mathbf s=(u_{xy},\,u_{xz}).
$$

绕 $x$ 轴转过角度 $\theta$ 时，$u_{xx}$ 和 $t$ 保持不变，$\mathbf s$ 转过 $\theta$，$\mathbf d$ 转过 $2\theta$。六重旋转对称性包含 $\theta=\pi$ 的转动，此时只有 $\mathbf s$ 变号，所以它不能与其他分量有交叉项。取 $\theta=\pi/3$ 时，$\mathbf d$ 转过 $2\pi/3$，没有保持不变的线性组合，因此它与 $u_{xx},t$ 也没有交叉项。$\mathbf d$ 和 $\mathbf s$ 各自的对称二次型在相应的转动下保持不变，只能正比于各自的模平方。

因此，横截面内的应变能只含 $t^2$ 和 $(u_{yy}-u_{zz})^2+4u_{yz}^2$ 两种组合。将它们展开，与张量式中的系数比较，得到

$$
\lambda_{yyyy}=\lambda_{zzzz},\qquad
2\lambda_{yzyz}=\lambda_{yyyy}-\lambda_{yyzz}.
$$

含轴向应变的交叉项正比于 $u_{xx}t$，而含 $x$ 指标的剪切项正比于 $u_{xy}^2+u_{xz}^2$，故

$$
\lambda_{xxyy}=\lambda_{xxzz},\qquad
\lambda_{xyxy}=\lambda_{xzxz}.
$$

### 写出弹性能

利用上述关系，五个独立弹性模量给出

$$
\boxed{
\begin{aligned}
F={}&\frac12\lambda_{xxxx}u_{xx}^2
+\frac12\lambda_{yyyy}(u_{yy}+u_{zz})^2
+\lambda_{xxyy}u_{xx}(u_{yy}+u_{zz})\\
&+2\lambda_{xyxy}(u_{xy}^2+u_{xz}^2)
+(\lambda_{yyyy}-\lambda_{yyzz})(u_{yz}^2-u_{yy}u_{zz}).
\end{aligned}
}
$$

剪切项的系数可直接从张量求和核对。例如 $u_{xy}^2$ 对应的四个指标组合给出 $\frac12(4\lambda_{xyxy})u_{xy}^2$。

材料中的复坐标变换 $\xi=x+iy,\ \eta=x-iy$ 把 $xy$ 平面作为横截面，采用的是六重轴沿 $z$ 的约定。在该约定下，模量等式最后一行的首项应为 $\lambda_{xzxz}$，与 $\lambda_{yzyz}$ 相等，相应能量中的 $u_{xz}^2+u_{yz}^2$ 应乘以 $2\lambda_{xzxz}$。上面的结果按题面取 $x$ 为六重轴。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 在任意(非正交的)坐标变换时, 必须区分矢量和张量的分量是逆变的还是协变的; 前者(通常用上标表示)的变换应和坐标的微分 $dx^{i}$ 的变换一样, 而后者(用下标表示)的变换和微分算子 $\partial/\partial x^{i}$ 的变换一样. 这时, 标量式(10.1)应写为

$$
F = \frac {1}{2} \lambda_ {i k l m} u ^ {i k} u ^ {l m}.
$$

在表达式(10.8)，(10.9)中，分量 $u_{ik}$ 以逆变方式变换。因此，为了建立在 $\xi,\eta,z$ 和x,y,z两种坐标中的张量 $\lambda_{iklm}$ 的分量之间的关系，必须把它们看作协变分量（自然，在直角坐标系中，逆变分量和协变分量是一样的）。对于变换(10.7)，我们有

$$
\frac {\partial}{\partial x} = \frac {\partial}{\partial \xi} + \frac {\partial}{\partial \eta}, \quad \frac {\partial}{\partial y} = i \left(\frac {\partial}{\partial \xi} - \frac {\partial}{\partial \eta}\right).
$$

将分量 $\lambda_{iklm}$ 作为这些算子的乘积进行变换，得到

$$
\begin{array}{r l} \lambda_ {x x x x} & = \lambda_ {y y y y} = 4 \lambda_ {\xi \eta \xi \eta} + 2 \lambda_ {\xi \xi \eta \eta}, \quad \lambda_ {x y x y} = 2 \lambda_ {\xi \xi \eta \eta}, \\ \lambda_ {x x y y} & = 4 \lambda_ {\xi \eta \xi \eta} - 2 \lambda_ {\xi \xi \eta \eta}, \quad \lambda_ {x x z z} = \lambda_ {y y z z} = 2 \lambda_ {\xi \eta z z}, \\ \lambda_ {x x z z} & = \lambda_ {y z y z} = 2 \lambda_ {\xi z \eta z}. \end{array}
$$

因此,自由能表达式(10.9)可以通过这些模量表示为如下形式:

$$
\begin{array}{r l} F & = \frac {1}{2} \lambda_ {x x x x} (u _ {x x} + u _ {y y}) ^ {2} + \frac {1}{2} \lambda_ {z z z z} u _ {z z} ^ {2} + \lambda_ {x x z z} (u _ {x x} + u _ {y y}) u _ {z z} + \\ & + 2 \lambda_ {x x x x} (u _ {x z} ^ {2} + u _ {y z} ^ {2}) + (\lambda_ {x x x x} - \lambda_ {x x y y}) (u _ {x y} ^ {2} - u _ {x x} u _ {y y}). \end{array}
$$

---
