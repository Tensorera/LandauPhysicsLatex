## 题面

> [中文第 6 卷 · §24 · 第 4 题 · 原书 PDF 第 113 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 4 题 · 原书 PDF 第 101 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

两块固定的平行平板相距 $h$，板间充满黏性流体。沿平板方向的压强梯度空间均匀，并随时间作简谐变化。求板间的周期流动。沿用式（24.4）的 $k$ 和 $\delta$。

## 解答

### 解题思路

沿板方向的压强梯度给各处流体施加相同的驱动。先求不含横向速度梯度的特解，再利用两壁的无滑移条件补上关于中面对称的速度修正。

### 周期速度分布

取两板中面为 $y=0$，沿压强梯度所在直线取 $x$ 轴。把单位质量的压力驱动写成

$$
-\frac{1}{\rho}\frac{\partial p}{\partial x}=a e^{-i\omega t}.
$$

充分发展的流动只有沿 $x$ 的速度分量 $v(y,t)$，对流项 $v\partial_xv$ 为零。动量方程和边界条件为

$$
\frac{\partial v}{\partial t}
=a e^{-i\omega t}+\nu\frac{\partial^2v}{\partial y^2},
\qquad
v\!\left(\pm\frac{h}{2},t\right)=0.
$$

令 $v=V(y)e^{-i\omega t}$。所得方程 $\nu V''+i\omega V=-a$ 有常数特解 $V_p=ia/\omega$。齐次解在两壁取相同的值，故其奇对称的正弦项系数为零。由 $V(h/2)=0$ 得

$$
v(y,t)=\frac{ia}{\omega}e^{-i\omega t}
\left[1-\frac{\cos(ky)}{\cos(kh/2)}\right].
$$

### 截面平均与两个极限

对板间宽度取平均，并用 $\int_{-h/2}^{h/2}\cos(ky)\,dy=2\sin(kh/2)/k$，可得

$$
\bar v(t)=\frac{1}{h}\int_{-h/2}^{h/2}v(y,t)\,dy
=\frac{ia}{\omega}e^{-i\omega t}
\left[1-\frac{2}{kh}\tan\!\left(\frac{kh}{2}\right)\right].
$$

当 $h/\delta\ll1$ 时，令 $q=kh/2$，利用 $\tan q/q=1+q^2/3+O(q^4)$ 和 $k^2=i\omega/\nu$，得到

$$
\bar v(t)\simeq\frac{ia}{\omega}e^{-i\omega t}
\left(-\frac{k^2h^2}{12}\right)
=\frac{ah^2}{12\nu}e^{-i\omega t}.
$$

此时截面速度近似为 $a e^{-i\omega t}(h^2/4-y^2)/(2\nu)$，即以瞬时压强梯度驱动的平板泊肃叶流，与式（17.5）一致。

当 $h/\delta\gg1$ 时，$\tan(kh/2)$ 趋于 $i$，其前面的因子 $2/(kh)$ 很小，故

$$
\bar v(t)\simeq\frac{ia}{\omega}e^{-i\omega t}.
$$

速度中的余弦比从两壁向流体内部按尺度 $\delta$ 衰减。大部分截面上的速度接近这个平均值，显著的速度梯度集中在两壁附近。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the $xz$ -plane half-way between the two planes, with the $x$ -axis parallel to the pressure gradient, which we write in the form

$$
- (1 / \rho) \partial p / \partial x = a e ^ {- i \omega t}.
$$

The velocity is everywhere in the $x$ -direction, and is determined by the equation

$$
\partial v / \partial t = a e ^ {- i \omega t} + v \partial^ {2} v / \partial y ^ {2}.
$$

The solution of this equation which satisfies the conditions v = 0 for $y = \pm \frac{1}{2}h$ is

$$
v = \frac {i a}{\omega} e ^ {- i \omega t} \left[ 1 - \frac {\cos k y}{\cos \frac {1}{2} k h} \right].
$$

The mean value of the velocity over a cross-section is

$$
\bar {v} = \frac {i a}{\omega} e ^ {- i \omega t} \left(1 - \frac {2}{k h} \tan \frac {1}{2} k h\right).
$$

For $h / \delta \ll 1$ this becomes

$$
\bar {v} \cong a e ^ {- i \omega t} h ^ {2} / 1 2 v,
$$

in agreement with (17.5), while for $h / \delta \gg 1$ we have

$$
\bar {v} \cong (i a / \omega) e ^ {- i \omega t},
$$

in accordance with the fact that in this case the velocity must be almost constant over the cross-section, varying only in a thin surface layer.

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
