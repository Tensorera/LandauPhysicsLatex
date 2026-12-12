## 题面

> [中文第 1 卷 · §9 · 第 1 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s09-problems.tex) / [英文第 1 卷 · §9 · 第 1 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s09-problems.tex)

用柱坐标 $r,\varphi,z$ 表示质点相对于坐标原点的角动量的笛卡儿坐标分量及其大小。

## 解答

### 解题思路

先在柱坐标的正交单位基下求叉积 $\mathbf R\times m\dot{\mathbf R}$。这样既能直接求角动量的大小，也只需将两个水平分量投影到笛卡儿坐标轴上。

### 柱坐标分量与笛卡儿投影

设质点质量为 $m$。单位矢量 $\mathbf e_r,\mathbf e_\varphi,\mathbf e_z$ 分别沿水平径向、方位角增大的方向和 $z$ 轴正向。由 $\dot{\mathbf e}_r=\dot\varphi\,\mathbf e_\varphi$ 得

$$
\mathbf R=r\mathbf e_r+z\mathbf e_z,\qquad
\dot{\mathbf R}=\dot r\,\mathbf e_r+r\dot\varphi\,\mathbf e_\varphi+\dot z\,\mathbf e_z.
$$

按右手定则展开叉积，

$$
\mathbf M=m\mathbf R\times\dot{\mathbf R}
=m\left[-rz\dot\varphi\,\mathbf e_r
+(z\dot r-r\dot z)\mathbf e_\varphi
+r^2\dot\varphi\,\mathbf e_z\right].
$$

代入 $\mathbf e_r=(\cos\varphi,\sin\varphi,0)$ 和 $\mathbf e_\varphi=(-\sin\varphi,\cos\varphi,0)$，得到

$$
\begin{aligned}
M_x&=m(r\dot z-z\dot r)\sin\varphi-mrz\dot\varphi\cos\varphi,\\
M_y&=-m(r\dot z-z\dot r)\cos\varphi-mrz\dot\varphi\sin\varphi,\\
M_z&=mr^2\dot\varphi.
\end{aligned}
$$

柱坐标单位基彼此正交，角动量的大小等于三个柱坐标分量平方和的平方根，

$$
|\mathbf M|=m\sqrt{(r\dot z-z\dot r)^2+r^2(r^2+z^2)\dot\varphi^2}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $M_{x}=m(r\dot{z}-z\dot{r})\sin\phi-mrz\dot{\phi}\cos\phi,$

$$
M _ {y} = - m (r \dot {z} - z \dot {r}) \cos \phi - m r z \dot {\phi} \sin \phi ,
$$

$$
M _ {z} = m r ^ {2} \dot {\phi},
$$

$$
M ^ {2} = m ^ {2} r ^ {2} \dot {\phi} ^ {2} (r ^ {2} + z ^ {2}) + m ^ {2} (r \dot {z} - z \dot {r}) ^ {2}.
$$

[Source: Mechanics, §9, Problem 1, English PDF p. 48.]

---
