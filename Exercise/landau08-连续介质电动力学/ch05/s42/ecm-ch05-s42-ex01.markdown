## 题面

> [中文第 8 卷 · §42 · 第 1 题 · 原书 PDF 第 203 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s42-problems.tex) / [英文第 8 卷 · §42 · 第 1 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s42-problems.tex)

求铁磁立方晶体的相对伸长随磁化方向 $\mathbf m$ 和测量方向 $\mathbf n$ 的变化规律。晶体可自由变形，取无内应力的情形。

## 解答

### 解题思路

沿 $\mathbf n$ 取一条线段。要求它的长度变化，只需把应变张量沿线段方向投影两次。再用立方晶体的磁致伸缩关系，把应变的各个分量写成磁化方向余弦的函数。

### 从应变求线段伸长

取立方体的三条棱为 $x,y,z$ 轴，$\mathbf m$ 和 $\mathbf n$ 均为单位矢量。原线段为 $l\mathbf n$。在线性应变近似下，若位移为 $\mathbf v$，则长度平方的增量为

$$
\delta(l^2)=2l^2 n_i n_k\partial_k v_i
=2l^2u_{ik}n_i n_k,
\qquad
u_{ik}=\frac12(\partial_k v_i+\partial_i v_k).
$$

这里对重复指标求和。第二个等号成立是因为 $n_i n_k$ 对称，位移梯度的反对称部分只引起刚体转动。由 $\delta(l^2)=2l\,\delta l$ 得

$$
\frac{\delta l}{l}=u_{ik}n_i n_k.
$$

在无内应力时，立方晶体的磁致伸缩应变在磁化方向余弦的二次阶可写为

$$ u_{ii}=u_0+a_1m_i^2\quad\text{（不对 $i$ 求和）}, \qquad u_{ik}=\frac{a_2}{2}m_i m_k\quad(i\ne k). $$  立方轴的置换使三个对角分量共用一个系数，三个剪切分量共用另一个系数。方向无关的应变 $u_0$ 只给所有测量方向加上同一个常数。取原题所用的伸长零点，略去该常数，得到  $$ \boxed{ \begin{aligned} \frac{\delta l}{l}={}&a_1 \bigl(m_x^2n_x^2+m_y^2n_y^2+m_z^2n_z^2\bigr)\\ &+a_2\bigl(m_xm_yn_xn_y+m_xm_zn_xn_z+m_ym_zn_yn_z\bigr). \end{aligned}} $$  每项剪切贡献在张量缩并中出现两次，所以最终交叉项的系数是 $a_2$。  ### 两种方向差  具有确定意义的是不同方向组合所得伸长的差。若 $\mathbf m=\mathbf e_x$，沿 $x$ 轴和沿 $y$ 轴的相对伸长之差是 $a_1$。  若 $\mathbf m=(1,1,1)/\sqrt3$，沿同一条体对角线测量时，$a_1$ 项为 $a_1/3$，三个交叉项各为 $a_2/9$。沿其他任一条体对角线测量时，可将 $\mathbf n$ 取成只有一个负分量的方向。$a_1$ 项仍为 $a_1/3$，三个交叉项中一项为 $a_2/9$、两项为 $-a_2/9$。两种测量的伸长之差为  $$ \left(\frac{\delta l}{l}\right)_{\parallel} -\left(\frac{\delta l}{l}\right)_{\text{另一条体对角线}} =\frac{4a_2}{9}. $$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The relative extension in the direction of the unit vector $\mathbf{n}$ is given in terms of the strain tensor by $\delta l / l = u_{ik}n_i n_k$ . Substituting $u_{ik}$ (in the absence of internal stresses) from (42.5), we have

$$
\delta l / l = a _ {1} (m _ {x} ^ {2} n _ {x} ^ {2} + m _ {y} ^ {2} n _ {y} ^ {2} + m _ {z} ^ {2} n _ {z} ^ {2}) + a _ {2} (m _ {x} m _ {y} n _ {x} n _ {y} + m _ {x} m _ {z} n _ {x} n _ {z} + m _ {y} m _ {z} n _ {y} n _ {z}).
$$

Only the difference in the values of this quantity for different directions m and n has absolute significance. For instance, if m is along the x-axis, the difference in the values of $\delta l/l$ along the x and y axes is $a_{1}$ . If m is along one of the spatial diagonals, the difference in the values of $\delta l/l$ in that direction and along the other three spatial diagonals is $4a_{2}/9$ .

---
