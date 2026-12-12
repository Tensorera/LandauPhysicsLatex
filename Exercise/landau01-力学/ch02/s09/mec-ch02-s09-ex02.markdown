## 题面

> [中文第 1 卷 · §9 · 第 2 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s09-problems.tex) / [英文第 1 卷 · §9 · 第 2 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s09-problems.tex)

用球坐标 $r,\theta,\varphi$ 表示质点相对于坐标原点的角动量的笛卡儿坐标分量及其大小。其中 $\theta$ 是从 $z$ 轴正向量起的极角，$\varphi$ 是方位角。

## 解答

### 解题思路

径向速度与位置矢量平行，对角动量没有贡献。先求极角和方位角变化产生的两项横向速度，再用叉积确定各自对角动量的贡献。

### 球坐标分量与笛卡儿投影

设质点质量为 $m$，$\mathbf e_r,\mathbf e_\theta,\mathbf e_\varphi$ 分别是径向、极角增大方向和方位角增大方向的单位矢量。固定 $r$ 时，沿经线的弧长元为 $r\,\mathrm d\theta$，沿纬线的弧长元为 $r\sin\theta\,\mathrm d\varphi$，所以

$$
\mathbf R=r\mathbf e_r,\qquad
\dot{\mathbf R}
=\dot r\,\mathbf e_r+r\dot\theta\,\mathbf e_\theta
+r\sin\theta\,\dot\varphi\,\mathbf e_\varphi.
$$

由 $\mathbf e_r\times\mathbf e_\theta=\mathbf e_\varphi$ 和 $\mathbf e_r\times\mathbf e_\varphi=-\mathbf e_\theta$，得到

$$
\mathbf M=mr^2\left(\dot\theta\,\mathbf e_\varphi
-\sin\theta\,\dot\varphi\,\mathbf e_\theta\right).
$$

用 $\mathbf e_\theta=(\cos\theta\cos\varphi,\cos\theta\sin\varphi,-\sin\theta)$ 和 $\mathbf e_\varphi=(-\sin\varphi,\cos\varphi,0)$ 投影到各坐标轴，

$$
\begin{aligned}
M_x&=-mr^2\left(\dot\theta\sin\varphi
+\dot\varphi\sin\theta\cos\theta\cos\varphi\right),\\
M_y&=mr^2\left(\dot\theta\cos\varphi
-\dot\varphi\sin\theta\cos\theta\sin\varphi\right),\\
M_z&=mr^2\dot\varphi\sin^2\theta.
\end{aligned}
$$

由 $\mathbf e_\theta$ 和 $\mathbf e_\varphi$ 的正交性可得角动量大小

$$
|\mathbf M|=mr^2\sqrt{\dot\theta^2+\dot\varphi^2\sin^2\theta}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $M_{x} = -mr^{2}(\dot{\theta}\sin\phi + \dot{\phi}\sin\theta\cos\theta\cos\phi)$ ,

$$
M _ {y} = m r ^ {2} (\dot {\theta} \cos \phi - \dot {\phi} \sin \theta \cos \theta \sin \phi),
$$

$$
M _ {z} = m r ^ {2} \dot {\phi} \sin^ {2} \theta ,
$$

$$
M ^ {2} = m ^ {2} r ^ {4} (\dot {\theta} ^ {2} + \dot {\phi} ^ {2} \sin^ {2} \theta).
$$

[Source: Mechanics, §9, Problem 2, English PDF p. 48.]

---
