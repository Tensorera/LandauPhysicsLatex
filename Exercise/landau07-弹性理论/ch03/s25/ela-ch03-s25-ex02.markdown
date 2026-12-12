## 题面

> [中文第 7 卷 · §25 · 第 2 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 2 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定长度为 $l$ 的均匀细杆的纵向固有振动频率，分别考虑杆的两端都自由和两端都固定的情形。

## 解答

### 解题思路

固定端要求轴向位移为零，自由端要求轴向应变为零。分别选取满足左端条件的正弦或余弦驻波，再用右端条件确定波数；零频率需代回原方程单独检查。

### 正频率模态

设杆轴坐标为 $0\le z\le l$，$E$ 为杨氏模量，$\rho$ 为质量密度。令轴向位移为 $u(z,t)=U(z)\cos(\omega t+\alpha)$。由 $\rho u_{tt}=E u_{zz}$ 得

$$
U''+k^2U=0,\qquad k=\omega\sqrt{\frac{\rho}{E}}.
$$

两端固定时，$U(0)=U(l)=0$。左端条件给出 $U(z)=A\sin(kz)$，右端条件给出 $\sin(kl)=0$。

两端自由时，轴向应力 $EU'$ 在两端都为零。对 $k>0$，$U'(0)=0$ 给出 $U(z)=A\cos(kz)$；此时 $U'(l)=-Ak\sin(kl)$，所以右端也给出 $\sin(kl)=0$。两种边界条件的正频率相同

$$
\boxed{\omega_n=\sqrt{\frac{E}{\rho}}\,\frac{n\pi}{l}},
\qquad n=1,2,\ldots .
$$

### 零频率模态

当 $\omega=0$ 时，$U''=0$，所以 $U(z)=A+Bz$。两端自由使 $B=0$，常量位移对应整根杆的刚体平移，是自由杆的零频率模态。两端固定则使 $A=B=0$，没有非平凡的零频率模态。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In either case $\omega = \sqrt{(E / \rho)} n\pi / l$ .

---
