## 题面

> [中文第 6 卷 · §112 · 第 2 题 · 原书 PDF 第 498 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch11-ex-s112-problems.tex) / [英文第 6 卷 · §112 · 第 2 题 · 原书 PDF 第 444 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch11-ex-s112-problems.tex)

均匀超声速气流绕过小压缩楔角，气流转角为 $\chi\ll 1$。与上一题相同，求从楔角顶点发出的附着弱支激波的位置和强度，但现在上游马赫数 $M_1$ 很大，满足 $M_1\chi\gg 1$。

## 解答

### 解题思路

在弱支上，激波角仍小，但它将与楔角同阶，因此法向马赫数 $M_1\sin\varphi$ 可以很大。先在小角度、强法向压缩的近似下求激波角，再用法向跃变关系计算波后的压强、密度和声速。

### 激波的位置与强度

设 $\varphi$ 为激波面与上游速度的夹角，$N=M_1\sin\varphi$。切向速度连续和法向激波跃变关系给出

$$
\tan\chi=
\frac{2\cot\varphi\,(N^2-1)}
     {M_1^2(\gamma+\cos 2\varphi)+2}.
$$

在小角弱支上，取 $\sin\varphi\simeq\varphi$、$\cot\varphi\simeq1/\varphi$，并在 $N\gg 1$ 时取 $N^2-1\simeq N^2$，得到

$$
\chi\simeq\frac{2\varphi}{\gamma+1},
\qquad
\boxed{\varphi\simeq\frac{\gamma+1}{2}\chi.}
$$

这个结果满足 $\varphi\ll1$ 和 $N\simeq(\gamma+1)M_1\chi/2\gg1$，与所用近似一致。由法向压强跃变，

$$
\frac{p_2}{p_1}
=1+\frac{2\gamma}{\gamma+1}(N^2-1)
\simeq\frac{2\gamma}{\gamma+1}M_1^2\varphi^2
\simeq\boxed{\frac{\gamma(\gamma+1)}{2}M_1^2\chi^2}.
$$

由于 $p_2/p_1\gg 1$，相对压强增量 $(p_2-p_1)/p_1$ 也具有同样的主项。

### 波后密度、速率和马赫数

法向激波的密度比与切向速度连续条件分别给出

$$
\frac{\rho_2}{\rho_1}
=\frac{(\gamma+1)N^2}{2+(\gamma-1)N^2}
\simeq\frac{\gamma+1}{\gamma-1},
\qquad
\frac{v_2}{v_1}=\frac{\cos\varphi}{\cos(\varphi-\chi)}
=1-O(\chi^2).
$$

由 $c^2=\gamma p/\rho$ 得到

$$
\frac{c_2^2}{c_1^2}
=\frac{p_2/p_1}{\rho_2/\rho_1}
\simeq\frac{\gamma(\gamma-1)}{2}M_1^2\chi^2.
$$

于是

$$
\boxed{
M_2=M_1\frac{v_2}{v_1}\frac{c_1}{c_2}
\simeq\frac{1}{\chi}\sqrt{\frac{2}{\gamma(\gamma-1)}}.
}
$$

波后气流仍为超声速。速率的相对降幅只有 $\chi^2$ 量级，故马赫数的主阶降幅由声速升高决定，$M_2/M_1\simeq c_1/c_2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case, $\phi$ and $\chi$ have the same order of magnitude. From (92.11), $\phi = \frac{1}{2} (\gamma + 1)\chi$ . The pressure ratio is, from (92.9),

$$
p _ {2} / p _ {1} = 2 \gamma \mathbf {M} _ {1} ^ {2} \phi^ {2} / (\gamma + 1) = \frac {1}{2} \gamma (\gamma + 1) \mathbf {M} _ {1} ^ {2} \chi^ {2}.
$$

The value of $M_{2}$ behind the shock is, from (92.12),

$$
\mathbf {M} _ {2} = \frac {1}{\chi} \sqrt {\frac {2}{\gamma (\gamma - 1)}},
$$

and thus remains large in comparison with unity but not in comparison with $1/\chi$ . In the same approximation,

$$
\rho_ {2} / \rho_ {1} = (\gamma + 1) / (\gamma - 1), \quad v _ {2} / v _ {1} = 1;
$$

the difference $v_{1}-v_{2}\sim v_{1}\chi^{2}$ . The decrease in the Mach number is therefore actually due only to the increase in the velocity of sound: $M_{2}/M_{1}=c_{1}/c_{2}$ .

---
