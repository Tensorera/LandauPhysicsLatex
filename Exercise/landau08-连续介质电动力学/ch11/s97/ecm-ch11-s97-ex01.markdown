## 题面

> [中文第 8 卷 · §97 · 第 1 题 · 原书 PDF 第 436 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s97-problems.tex) / [英文第 8 卷 · §97 · 第 1 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s97-problems.tex)

取介电张量的三条主轴为坐标轴。试用无量纲波法线矢量 $\mathbf n=c\mathbf k/\omega$ 的分量 $n_x,n_y,n_z$ 表示射线矢量 $\mathbf s$ 的各分量。

## 解答

### 解题思路

固定频率后，射线方向是所选波矢面的法线。把波矢面写成 $f(\mathbf n)=0$，求梯度得到法线方向，再用 $\mathbf n\cdot\mathbf s=1$ 确定大小。

### 波矢面的方程

记 $\varepsilon_i=\varepsilon^{(i)}$，其中 $i=x,y,z$。平面波满足 $\mathbf D=-\mathbf n\times(\mathbf n\times\mathbf E)$，而在主轴坐标中 $D_i=\varepsilon_i E_i$。因此
$$
(\varepsilon_i-\mathbf n^2)E_i+n_i(\mathbf n\cdot\mathbf E)=0.
$$
存在非零电场的条件是系数矩阵的行列式为零。展开行列式，记
$$
\begin{aligned}
Q&=n_x^2+n_y^2+n_z^2,\\
A&=\varepsilon_xn_x^2+\varepsilon_yn_y^2+\varepsilon_zn_z^2,\\
B&=\varepsilon_x(\varepsilon_y+\varepsilon_z)n_x^2
  +\varepsilon_y(\varepsilon_x+\varepsilon_z)n_y^2
  +\varepsilon_z(\varepsilon_x+\varepsilon_y)n_z^2,\\
C&=\varepsilon_x\varepsilon_y\varepsilon_z,
\end{aligned}
$$
则波矢面方程 (97.10) 可写为 $f=AQ-B+C=0$。

### 求法线并归一化

在波矢面的正则点，
$$
\mathbf s=\frac{\nabla_{\mathbf n}f}{\mathbf n\cdot\nabla_{\mathbf n}f}.
$$
对任一坐标 $n_i$ 求导，令 $j,k$ 为另外两个坐标指标，得到
$$
\frac{\partial f}{\partial n_i}
=2n_i\bigl[\varepsilon_i Q+A-\varepsilon_i(\varepsilon_j+\varepsilon_k)\bigr].
$$
由于 $AQ$ 是四次齐次式、$B$ 是二次齐次式，且在波矢面上 $AQ=B-C$，有
$$
\mathbf n\cdot\nabla_{\mathbf n}f
=4AQ-2B=2(B-2C).
$$
所以三个分量分别为
$$
\begin{aligned}
s_x&=\frac{n_x}{2C-B}\bigl[
\varepsilon_x(\varepsilon_y+\varepsilon_z)-2\varepsilon_x n_x^2
-(\varepsilon_x+\varepsilon_y)n_y^2-(\varepsilon_x+\varepsilon_z)n_z^2\bigr],\\
s_y&=\frac{n_y}{2C-B}\bigl[
\varepsilon_y(\varepsilon_x+\varepsilon_z)-(\varepsilon_y+\varepsilon_x)n_x^2
-2\varepsilon_y n_y^2-(\varepsilon_y+\varepsilon_z)n_z^2\bigr],\\
s_z&=\frac{n_z}{2C-B}\bigl[
\varepsilon_z(\varepsilon_x+\varepsilon_y)-(\varepsilon_z+\varepsilon_x)n_x^2
-(\varepsilon_z+\varepsilon_y)n_y^2-2\varepsilon_z n_z^2\bigr].
\end{aligned}
$$
这样写也适用于某个 $n_i=0$ 的正则点，此时对应的 $s_i=0$。若两支在该点简并而使 $\nabla_{\mathbf n}f=0$，须用各自分支的法线求射线方向。例如各向同性时，行列式含有重因子，直接用球面 $\mathbf n^2=\varepsilon$ 可得 $\mathbf s=\mathbf n/\varepsilon$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Differentiating the left-hand side of the equation $f(\mathbf{n}) = 0$ (97.10) with respect to $n_i$ and determining from the condition $\mathbf{n} \cdot \mathbf{s} = 1$ the proportionality coefficient between $s_i$ and $\partial f / \partial n_i$ , we obtain the following relations between the vectors $s$ and $n$ :

$$
\frac {s _ {x}}{n _ {x}} = \frac {\varepsilon^ {(x)} (\varepsilon^ {(y)} + \varepsilon^ {(z)}) - 2 \varepsilon^ {(x)} n _ {x} ^ {2} - (\varepsilon^ {(x)} + \varepsilon^ {(y)}) n _ {y} ^ {2} - (\varepsilon^ {(x)} + \varepsilon^ {(z)}) n _ {z} ^ {2}}{2 \varepsilon^ {(x)} \varepsilon^ {(y)} \varepsilon^ {(z)} - n _ {x} ^ {2} \varepsilon^ {(x)} (\varepsilon^ {(y)} + \varepsilon^ {(z)}) - n _ {y} ^ {2} \varepsilon^ {(y)} (\varepsilon^ {(x)} + \varepsilon^ {(z)}) - n _ {z} ^ {2} \varepsilon^ {(z)} (\varepsilon^ {(x)} + \varepsilon^ {(y)})}
$$

and similarly for $s_{y}$ , $s_{z}$ .

---
