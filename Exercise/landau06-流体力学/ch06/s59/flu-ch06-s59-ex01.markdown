## 题面

> [中文第 6 卷 · §59 · 第 1 题 · 原书 PDF 第 277 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch06-ex-s59-problems.tex) / [英文第 6 卷 · §59 · 第 1 题 · 原书 PDF 第 246 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch06-ex-s59-problems.tex)

求两种理想气体组成的混合物的压强扩散系数。

## 解答

### 解题思路

压强梯度项和质量分数梯度项来自同一个单位质量化学势差对压强、组分的导数。用质量分数表示分子数，再分别求这两个导数，即可得到压强扩散系数。

### 质量分数与化学势

设 $c$ 是气体 1 的质量分数，$m_i$ 是组分 $i$ 的单个分子质量。在单位质量混合物中，组分分子数为

$$
n_1=\frac{c}{m_1},
\qquad n_2=\frac{1-c}{m_2},
\qquad S=n_1+n_2.
$$

设 $k_{\mathrm B}$ 为玻尔兹曼常量，$T$ 为绝对温度，$p$ 为总压强。理想气体混合物的比容为 $V=k_{\mathrm B}TS/p$。若 $\mu_i$ 表示每个分子的化学势，扩散所用的单位质量化学势差为

$$
\mu=\frac{\mu_1}{m_1}-\frac{\mu_2}{m_2}.
$$

压强扩散系数 $k_p$ 的约定是，在组分 1 相对质心的扩散流中，用 $\nabla c+k_p\nabla p/p$ 表示组分与压强梯度的贡献。按等温下化学势差的梯度展开，

$$
k_p=p\frac{(\partial\mu/\partial p)_{T,c}}
{(\partial\mu/\partial c)_{T,p}}.
$$

### 求两个偏导数

用单位质量吉布斯自由能 $G$ 表示，有 $(\partial G/\partial c)_{T,p}=\mu$ 和 $(\partial G/\partial p)_{T,c}=V$，因此

$$
\left(\frac{\partial\mu}{\partial p}\right)_{T,c}
=\left(\frac{\partial V}{\partial c}\right)_{T,p}
=\frac{k_{\mathrm B}T}{p}
\left(\frac1{m_1}-\frac1{m_2}\right).
$$

再令 $x_i=n_i/S$ 为分子数分数。理想混合物满足 $\mu_i=f_i(p,T)+k_{\mathrm B}T\ln x_i$，故

$$
\begin{aligned}
\left(\frac{\partial\mu}{\partial c}\right)_{T,p}
&=k_{\mathrm B}T
\left[
\frac{1}{m_1c}+\frac{1}{m_2(1-c)}
-\frac{(1/m_1-1/m_2)^2}{S}
\right]\\
&=\frac{k_{\mathrm B}T}{m_1m_2c(1-c)S}.
\end{aligned}
$$

代入系数定义，得到

$$
\boxed{
k_p=(m_2-m_1)c(1-c)
\left(\frac{1-c}{m_2}+\frac{c}{m_1}\right).
}
$$

$k_p$ 无量纲，且在两种分子的质量相等时为零。若组分 1 较轻，则 $k_p>0$，所以在浓度均匀、等温且无其他扩散驱动力时，压强梯度使组分 1 相对质心向低压方向扩散。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have for the specific volume $V = kT(n_1 + n_2) / p$ (the notation is that used in the second footnote to §58), and the chemical potentials are (see SP 1, §93)

$$
\begin{array}{l} \mu_ {1} = f _ {1} (p, T) + T \log [ n _ {1} / (n _ {1} + n _ {2}) ], \\ \mu_ {2} = f _ {2} (p, T) + T \log [ n _ {2} / (n _ {1} + n _ {2}) ]. \end{array}
$$

The numbers $n_{1}$ and $n_{2}$ are expressed in terms of the concentration of the first component by $n_{1}m_{1}=c$ , $n_{2}m_{2}=1-c$ . A calculation using formula (59.10) gives

$$
k _ {p} = (m _ {2} - m _ {1}) c (1 - c) \left[ \frac {1 - c}{m _ {2}} + \frac {c}{m _ {1}} \right].
$$

---
