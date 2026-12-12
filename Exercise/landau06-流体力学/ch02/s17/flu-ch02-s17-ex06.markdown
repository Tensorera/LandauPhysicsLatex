## 题面

> [中文第 6 卷 · §17 · 第 6 题 · 原书 PDF 第 76 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex) / [英文第 6 卷 · §17 · 第 6 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex)

求黏性理想气体在圆截面管道内作定常等温流动时，压强沿管道如何下降。提示：理想气体的动力黏度 $\eta$ 与压强无关。

## 解答

### 解题思路

压强沿程改变时，气体密度也随之改变。先用短管段上的泊肃叶速度剖面把局部压强梯度与恒定的质量流量联系起来，再用等温状态方程消去密度。

### 局部流量与压强梯度

设管半径为 $R$，$x$ 沿流动方向，$r$ 是到管轴的距离。取压强在一个管径尺度上变化很小、轴向惯性可忽略的定常层流。每个短管段内的横截面速度剖面可用局部压强梯度近似计算。由轴向黏性平衡、管轴处速度有限以及管壁无滑移，得到

$$
\eta\frac{1}{r}\frac{\partial}{\partial r}
\left(r\frac{\partial v}{\partial r}\right)=\frac{\mathrm dp}{\mathrm dx},
\qquad
v(r,x)=-\frac{1}{4\eta}\frac{\mathrm dp}{\mathrm dx}(R^2-r^2).
$$

在此近似下截面内密度为 $\rho(x)$。定常质量守恒要求通过各截面的质量流量 $Q$ 相同，故

$$
Q=2\pi\rho(x)\int_0^R v(r,x)\,r\,\mathrm dr
=-\frac{\pi\rho(x)R^4}{8\eta}\frac{\mathrm dp}{\mathrm dx}.
$$

### 沿程压强和两端压降

令 $m$ 为单个分子的质量，并以能量为单位表示温度 $T$。若温度用开尔文表示，以下各式中的 $T$ 取为 $k_{\mathrm B}T_{\mathrm K}$。理想气体状态方程给出 $\rho=mp/T$，其中 $p$ 是绝对压强。由于等温且 $\eta$ 与压强无关，

$$
p\frac{\mathrm dp}{\mathrm dx}
=-\frac{8\eta QT}{\pi mR^4},
\qquad
\frac{\mathrm d(p^2)}{\mathrm dx}
=-\frac{16\eta QT}{\pi mR^4}.
$$

设 $p_{\rm in}=p(0)$、$p_{\rm out}=p(l)$，积分得到

$$
p(x)=\sqrt{p_{\rm in}^2-\frac{16\eta QT}{\pi mR^4}x},
\qquad
p_{\rm in}^2-p_{\rm out}^2
=\frac{16\eta QT}{\pi mR^4}l.
$$

因此，压强平方沿管道线性下降，越接近低压端，压强梯度的绝对值越大。压降也可写成

$$
\Delta p=p_{\rm in}-p_{\rm out}
=\frac{16\eta QT\,l}{\pi mR^4(p_{\rm in}+p_{\rm out})}.
$$

两种题解都把压强平方之差写为 $p_2^2-p_1^2$，只说明了两者是端点压强。取 $Q>0$ 时，$p_2$ 对应入口，$p_1$ 对应出口。若两端压强相差很小，用平均压强对应的密度代入，压降就化为常密度的泊肃叶结果。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Over any short section of the pipe the gas may be supposed incompressible, provided that the pressure gradient is not too great, and we can therefore use formula (17.10), according to which

$$
- \frac {\mathrm{d} p}{\mathrm{d} x} = \frac {8 \eta Q}{\pi \rho R ^ {4}}.
$$

Over greater distances, however, $\rho$ varies, and the pressure is not a linear function of x. According to the equation of state, the gas density $\rho = mp/T$ , where m is the mass of a molecule, so that

$$
- \frac {\mathrm{d} p}{\mathrm{d} x} = \frac {8 \eta Q T}{\pi m R ^ {4}} \cdot \frac {1}{p}
$$

(The discharge $Q$ of the gas through the tube is obviously the same, whether or not the gas is incompressible.) From this we find

$$
p _ {2} ^ {2} - p _ {1} ^ {2} = \frac {1 6 \eta Q T}{\pi m R ^ {4}} l,
$$

where $p_2, p_1$ are the pressures at the ends of a section of the tube with length $l$ .

---
