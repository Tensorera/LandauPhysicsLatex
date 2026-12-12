## 题面

> [中文第 8 卷 · §120 · 第 1 题 · 原书 PDF 第 547 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s120-problems.tex) / [英文第 8 卷 · §120 · 第 1 题 · 原书 PDF 第 446 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s120-problems.tex)

求散射的未移动谱线中，中心线与双线的强度比的精确公式。双线的强度取两条分量的积分强度之和。（И. Л. 法别林斯基，1956）

## 解答

### 解题思路

中心线来自等压熵涨落，双线来自绝热声波。先把介电常数涨落分解成这两部分，分别求其方差，再用热力学关系整理比值。

### 中心线与双线的积分强度

用 $\rho$ 表示质量密度，$s$ 表示单位质量的熵，$c_p,c_v$ 表示单位质量的定压、定容热容，$\varepsilon$ 表示介电常数。以下取温度 $T$ 为能量单位，即令 $k_{\mathrm B}=1$。以 $s,P$ 为独立变量，有

$$
\delta\varepsilon
=
\left(\frac{\partial\varepsilon}{\partial T}\right)_P
\frac{T}{c_p}\,\delta s
+
\left(\frac{\partial\varepsilon}{\partial\rho}\right)_s
\left(\frac{\partial\rho}{\partial P}\right)_s\delta P.
$$

第一项用了 $(\partial T/\partial s)_P=T/c_p$，它给出等压热涨落的散射。第二项是绝热压力涨落引起的散射，传播方向相反的声学分量给出双线。

为求两项的方差，记比容为 $v=1/\rho$，取一小块平衡体积 $V$。热力学涨落的二次型为 $\rho V(\delta T\,\delta s-\delta P\,\delta v)/2$。将 $\delta T$ 和 $\delta v$ 都用 $\delta s,\delta P$ 表示，由焓的麦克斯韦关系 $(\partial T/\partial P)_s=(\partial v/\partial s)_P$，交叉项相消。于是

$$
\left\langle(\delta s)^2\right\rangle=\frac{c_p}{\rho V},
\qquad
\left\langle(\delta P)^2\right\rangle
=-\frac{T}{\rho V(\partial v/\partial P)_s}
=\frac{T\rho}{V(\partial\rho/\partial P)_s}.
$$

两种散射的公共光学因子在取比值时消去。因此，记中心线及双线的积分强度分别为 $h_{\mathrm{cl}}$ 和 $h_{\mathrm d}$，得到

$$
\boxed{
\frac{h_{\mathrm{cl}}}{h_{\mathrm d}}
=
\frac{\dfrac{T}{c_p\rho^2}
\left(\dfrac{\partial\varepsilon}{\partial T}\right)_P^2}
{\left(\dfrac{\partial\varepsilon}{\partial\rho}\right)_s^2
 \left(\dfrac{\partial\rho}{\partial P}\right)_s}
}.
$$

### 用热容比表示结果

由 $ds=(c_p/T)\,dT-(\partial v/\partial T)_P\,dP$ 得

$$
\left(\frac{\partial T}{\partial P}\right)_s
=\frac{T}{c_p}\left(\frac{\partial v}{\partial T}\right)_P
=-\frac{T}{c_p\rho^2}
\left(\frac{\partial\rho}{\partial T}\right)_P.
$$

将它代入 $\rho=\rho(T,P)$ 的全微分，有

$$
\left(\frac{\partial\rho}{\partial P}\right)_s
=
\left(\frac{\partial\rho}{\partial P}\right)_T
-\frac{T}{c_p\rho^2}
\left(\frac{\partial\rho}{\partial T}\right)_P^2.
$$

这里第一项必须是在恒温下对压力求导。英文 OCR 中的 $(\partial\rho/\partial T)_T$ 与全微分及等式的量纲均不相符。再由 $ds=(c_v/T)\,dT+(\partial P/\partial T)_v\,dv$ 在等压路径上可得

$$
c_p-c_v
=-T\frac{(\partial v/\partial T)_P^2}{(\partial v/\partial P)_T}
=\frac{T}{\rho^2}
\frac{(\partial\rho/\partial T)_P^2}{(\partial\rho/\partial P)_T}.
$$

消去 $(\partial\rho/\partial P)_T$，得到书中形式

$$
\boxed{
\frac{h_{\mathrm{cl}}}{h_{\mathrm d}}
=
\left(\frac{c_p}{c_v}-1\right)
\left[
\frac{(\partial\varepsilon/\partial T)_P}
{(\partial\varepsilon/\partial\rho)_s(\partial\rho/\partial T)_P}
\right]^2
}.
$$

在朗道–普拉切克近似下，把 $\varepsilon$ 视为仅随 $\rho$ 变化。由链式法则，方括号中的比值为 $1$，强度比化为 $c_p/c_v-1$。若 $(\partial\rho/\partial T)_P=0$，改用前一个方差比公式，它仍能处理介电常数对温度有显式依赖的情形。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As noted in the text, the second term in (120.3) gives the doublet intensity. The first term arises from isobaric entropy fluctuations, and therefore gives the intensity of the central line. Thus

$$
\frac {h _ {\mathrm{cl}}}{h _ {d}} = \frac {T}{c _ {p} \rho^ {2}} \bigg (\frac {\partial \varepsilon}{\partial T} \bigg) _ {P} ^ {2} \Bigg / \bigg (\frac {\partial \varepsilon}{\partial \rho} \bigg) _ {s} ^ {2} \bigg (\frac {\partial \rho}{\partial P} \bigg) _ {s}.
$$

From the thermodynamic relations (120.7) and

$$
\left(\frac {\partial \rho}{\partial P}\right) _ {s} = \left(\frac {\partial \rho}{\partial T}\right) _ {T} - \frac {T}{c _ {p} \rho^ {2}} \left(\frac {\partial \rho}{\partial T}\right) _ {P} ^ {2}.
$$

(see SP 1, (16.15)), we find

$$
\left(\frac {\partial \rho}{\partial P}\right) _ {x} = \frac {c _ {v}}{c _ {p} - c _ {v}} \frac {T}{c _ {p} \rho^ {2}} \left(\frac {\partial \rho}{\partial T}\right) _ {P} ^ {2}.
$$

<!-- Source PDF p. 447 -->

The final result is

$$
\frac {h _ {e l}}{h _ {d}} = \left(\frac {c _ {p}}{c _ {v}} - 1\right) \left[ \left(\frac {\partial \varepsilon}{\partial T}\right) _ {P} / \left(\frac {\partial \varepsilon}{\partial \rho}\right) _ {s} \left(\frac {\partial \rho}{\partial T}\right) _ {P} \right] ^ {2}.
$$

In the Landau–Placzek approximation, the expression in the square brackets is unity.

---
