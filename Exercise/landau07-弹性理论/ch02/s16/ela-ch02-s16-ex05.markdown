## 题面

> [中文第 7 卷 · §16 · 第 5 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex) / [英文第 7 卷 · §16 · 第 5 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex)

求圆管的扭转刚度。圆管的内半径为 $R_1$，外半径为 $R_2$。

## 解答

### 解题思路

圆管的自由边界都是同心圆。可以像实心圆杆那样先尝试无翘曲位移，再检查所得剪应力是否沿圆周切向。这样既能处理内、外两个自由面，也能直接积分求扭矩。

### 环形截面的应力与扭矩

令 $z$ 轴沿管轴，$\tau$ 为单位长度扭角，$\mu$ 为剪切模量。取 $u_x=-\tau zy$、$u_y=\tau zx$、$u_z=0$，所得剪应力为

$$
(\sigma_{xz},\sigma_{yz})=\mu\tau(-y,x).
$$

这个向量在每个同心圆上都沿切向，因而与内、外边界的法线点积均为零。它也满足截面内的应力平衡，所取轴向位移在绕孔一周后保持单值。

对应的应力函数为

$$
\chi(r)=\frac{R_2^2-r^2}{4}.
$$

外边界上 $\chi=0$，内边界上 $\chi=(R_2^2-R_1^2)/4$。自由表面只要求 $\chi$ 在各条边界上分别为常数，所以内边界的值可以非零。

剪应力大小为 $\mu\tau r$，其对管轴的力臂为 $r$，故

$$
M=\int_{R_1}^{R_2}(\mu\tau r)\,r\,2\pi r\,\mathrm dr
=\frac{\pi\mu\tau}{2}(R_2^4-R_1^4).
$$

因此

$$
\boxed{C=\frac{M}{\tau}=\frac{\pi\mu}{2}(R_2^4-R_1^4).}
$$

令 $R_1=0$ 即得实心圆杆的结果。若壁厚 $h=R_2-R_1$ 远小于中面半径 $R_m=(R_1+R_2)/2$，则首阶结果为 $C\simeq2\pi\mu R_m^3 h$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The function $\chi = \frac{1}{4}(R_2^2 - r^2)$ (in polar co-ordinates) satisfies the condition (16.13) at both boundaries of the annular cross-section of the pipe. From formula (16.17) we then find $C = \frac{1}{2}\mu \pi(R_2^4 - R_1^4)$ .

---
