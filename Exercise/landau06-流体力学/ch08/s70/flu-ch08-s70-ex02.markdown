## 题面

> [中文第 6 卷 · §70 · 第 2 题 · 原书 PDF 第 322 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s70-problems.tex) / [英文第 6 卷 · §70 · 第 2 题 · 原书 PDF 第 283 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s70-problems.tex)

求半径为 $a$ 的刚性球形容器内球对称声振动的本征频率。

## 解答

### 解题思路

先用球心处的有限性选出允许的径向驻波，再让球壁处的径向流速为零。这样，求本征频率就化为求一个关于无量纲波数 $ka$ 的方程的正根。

### 径向驻波与频率方程

设速度势为 $\varphi(r,t)=\operatorname{Re}[\Phi(r)e^{-i\omega t}]$，其中 $\omega$ 是角频率，$k=\omega/c$。把球对称亥姆霍兹方程写成

$$
\frac{\mathrm d^2(r\Phi)}{\mathrm dr^2}+k^2r\Phi=0.
$$

对于 $k>0$，$r\Phi$ 是 $\sin kr$ 与 $\cos kr$ 的线性组合。余弦项除以 $r$ 后在球心发散，故正则解为 $\Phi(r)=A\sin(kr)/r$。刚性球壁要求 $\Phi'(a)=0$，即

$$
ka\cos(ka)-\sin(ka)=0.
$$

令 $x=ka$。$\cos x=0$ 的点不满足这个方程，因此正频率满足

$$
\tan x=x,\qquad
\omega_n=\frac{c}{a}x_n,\qquad n=1,2,\ldots,
$$

其中 $x_n$ 是区间 $(n\pi,n\pi+\pi/2)$ 内的唯一根。该区间上 $\tan x-x$ 从负值增至正无穷，且导数为 $\tan^2 x$。$x=0$ 对应空间均匀的静态模式，求声振动频率时取正根。最低正根为 $x_1\simeq4.4934$，所以

$$
\boxed{\omega_1\simeq 4.49\,\frac{c}{a}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the boundary condition $\partial\phi/\partial r=0$ for $r=a$ (where $\phi$ is given by (70.5)) we find $\tan ka=ka$ , which determines the characteristic frequencies. The first (lowest) frequency is $\omega_{1}=4\cdot49c/a$ .

---
