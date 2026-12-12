## 题面

> [中文第 8 卷 · §101 · 第 4 题 · 原书 PDF 第 455 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex) / [英文第 8 卷 · §101 · 第 4 题 · 原书 PDF 第 368 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex)

试确定磁场引起的回转矢量在高频极限下对频率的依赖关系。

## 解答

### 解题思路

高频下可用自由电子的运动方程求光电流。先求电场直接驱动的电子速度，再将它代入静磁场的洛伦兹力求一阶横向速度，最后由电流得到介电响应的旋性部分。

### 高频下的电子速度

采用高斯单位制。设电子的电荷 $e=-|e|$、质量 $m$、数密度 $N$，恒定外磁场为 $\mathbf H$，波的电场随时间按 $e^{-\mathrm i\omega t}$ 变化。在频率远高于束缚运动的特征频率时，束缚力可在主导阶略去。电子速度复振幅 $\mathbf v$ 满足
$$
-\mathrm i\omega m\mathbf v
=e\mathbf E+\frac{e}{c}\mathbf v\times\mathbf H.
$$
当 $\omega\gg |e|H/(mc)$ 时，按磁场作逐次近似，
$$
\mathbf v^{(0)}=\frac{\mathrm i e}{m\omega}\mathbf E,\qquad
\mathbf v^{(1)}=\frac{\mathrm i e}{mc\omega}\mathbf v^{(0)}\times\mathbf H
=-\frac{e^2}{m^2c\omega^2}\mathbf E\times\mathbf H.
$$

### 从光电流读出回转矢量

电流密度 $\mathbf j=Ne(\mathbf v^{(0)}+\mathbf v^{(1)})$ 与极化强度 $\mathbf P$ 的关系为 $\mathbf j=-\mathrm i\omega\mathbf P$。于是
$$
\mathbf D=\mathbf E+4\pi\mathbf P
=\left(1-\frac{4\pi Ne^2}{m\omega^2}\right)\mathbf E
-\mathrm i\frac{4\pi Ne^3}{cm^2\omega^3}\mathbf E\times\mathbf H.
$$
按 $\mathbf D=\varepsilon(\omega)\mathbf E+\mathrm i\mathbf E\times\mathbf g$ 定义回转矢量，得到
$$
\mathbf g=f(\omega)\mathbf H,\qquad
f(\omega)=-\frac{4\pi Ne^3}{cm^2\omega^3}
=\frac{4\pi N|e|^3}{cm^2\omega^3}.
$$
因此固定外磁场时，回转矢量按 $\omega^{-3}$ 衰减。在这一符号约定下，电子贡献使 $\mathbf g$ 与 $\mathbf H$ 同向。将 $\varepsilon(\omega)=1-4\pi Ne^2/(m\omega^2)$ 求导，还可把该高频结果写成
$$
f(\omega)=\frac{|e|}{2mc}\frac{\mathrm d\varepsilon}{\mathrm d\omega}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculations are similar to those in §78, except that the electron equation of motion must include the Lorentz force due to the static external magnetic field H:

$$
m \frac {\mathrm{d} \mathbf {v} ^ {\prime}}{\mathrm{d} t} = e \mathbf {E} _ {0} e ^ {- i \omega t} + e \mathbf {v} ^ {\prime} \times \mathbf {H} / c,
$$

where $e = -|e|$ is the electron charge. If $\omega \gg |e|H, mc$ , this equation can be solved by successive approximations. As far as terms of the first order in H we have

$$
\mathbf {v} ^ {\prime} = \frac {i e}{m \omega} \mathbf {E} - \frac {e ^ {2}}{m ^ {2} \omega^ {2} c} \mathbf {E} \times \mathbf {H},
$$

<!-- Source PDF p. 369 -->

and the induction is then

$$
\mathbf {D} = \varepsilon (\omega)   \mathbf {E} + i f (\omega)   \mathbf {E} \times \mathbf {H},
$$

where $\varepsilon (\omega)$ is given by (78.1) and $f(\omega) = -4\pi Ne^3 /cm^2\omega^3 = (|e| / 2mc)\mathrm{d}\varepsilon /\mathrm{d}\omega$ (H. Becquerel, 1897).

---
