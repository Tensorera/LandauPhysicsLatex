## 题面

> [中文第 3 卷 · §87 · 第 3 题 · 原书 PDF 第 324 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s87-problems.tex) / [英文第 3 卷 · §87 · 第 3 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s87-problems.tex)

一双原子分子具有恒定的分子偶极矩。求它的 $^{1}\Sigma$ 谱项在外电场中的斯塔克分裂。

## 解答

### 解题思路

$^{1}\Sigma$ 谱项的轴投影为零，转动态的偶极对角矩阵元也为零。最低阶位移来自二阶微扰，只需在同一振动能级的转动梯级中找出 $n_z$ 能连接的态，并分别保留向上、向下耦合的能量分母。

### 二阶转动贡献

这里 $S=\Lambda=0$，所以 $J=K$。记 $M_K$ 为 $K$ 在外电场方向上的投影，$\theta$ 为分子轴与电场的夹角。设 $\mathbf d=d\mathbf n$，则 $\hat V=-d\mathcal E\cos\theta$。在刚性转子近似下，同一振动能级内的转动能为
$$
E_K=BK(K+1),
$$
其中 $B>0$ 是该振动能级的转动常量。用归一化球谐函数的递推关系，
$$
\cos\theta\,Y_{KM_K}
=
\sqrt{\frac{K^2-M_K^2}{(2K-1)(2K+1)}}\,Y_{K-1,M_K}
+
\sqrt{\frac{(K+1)^2-M_K^2}{(2K+1)(2K+3)}}\,Y_{K+1,M_K}.
$$
$K=0$ 时只保留第二项。关系式显示 $M_K$ 保持不变，一阶对角元为零，二阶只需计入 $K\pm1$。在恒定偶极矩和刚性转子近似下，这是给定振动能级内的贡献。对其余电子谱项的虚跃迁，能量分母通常远大于转动间隔。

对 $K\ge1$，两个能量分母分别是 $E_K-E_{K-1}=2BK$ 和 $E_K-E_{K+1}=-2B(K+1)$。因此
$$
\begin{aligned}
\Delta E_{M_K}^{(2)}
&=\frac{d^2\mathcal E^2}{2B(2K+1)}
\left[
\frac{K^2-M_K^2}{K(2K-1)}
-\frac{(K+1)^2-M_K^2}{(K+1)(2K+3)}
\right]\\
&=\boxed{
\frac{d^2\mathcal E^2}{2BK(K+1)(2K-1)(2K+3)}
\left[K(K+1)-3M_K^2\right]
}.
\end{aligned}
$$
通分时，方括号中的分子为 $(2K+1)[K(K+1)-3M_K^2]$。位移只依赖 $M_K^2$，因此 $\pm M_K$ 两个分量仍然简并。场强的二次方来自两个偶极矩阵元的乘积，量纲为 $(d\mathcal E)^2/B$，即能量。

### 转动基态

$K=0$ 只有 $M_K=0$，且只与 $K'=1,M_K'=0$ 耦合。对应的矩阵元模平方为 $1/3$，能量分母为 $-2B$，所以
$$
\boxed{\Delta E_{00}^{(2)}=-\frac{d^2\mathcal E^2}{6B}}.
$$
此态只发生整体位移。负号与唯一的虚跃迁通向更高能级一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $\Lambda = 0$ the linear effect is absent, and we must go to the second approximation of perturbation theory. In the summation in the general formula (38,10), it is sufficient to retain only those terms which correspond to transitions between rotational components of the electron term concerned; for other terms the energy differences in the denominators are large. Thus we find

$$
\Delta E = d ^ {2} \mathcal {E} ^ {3} \biggl \{\frac {| \langle K M _ {K} | n _ {z} | K - 1 , M _ {K} \rangle | ^ {2}}{E _ {K} - E _ {K - 1}} + \frac {| \langle K M _ {K} | n _ {z} | K + 1 , M _ {K} \rangle | ^ {2}}{E _ {K} - E _ {K + 1}} \biggr \},
$$

where $E_{K} = BK(K + 1)$ . A simple calculation gives

$$
\Delta E = \frac {d ^ {2} \mathcal {E} ^ {2}}{B} \frac {K (K + 1) - 3 M _ {K} {} ^ {2}}{2 K (K + 1) (2 K - 1) (2 K + 3)}.
$$

Original footnotes

† It may seem that there is here a contradiction of the general assertion that there is no linear Stark effect (§76). In fact, of course, there is no contradiction, since the presence of a linear Stark effect is here due to the double degeneracy of the levels with $\Omega \neq 0$ ; the formula obtained is therefore applicable provided that the energy of the Stark splitting is large compared with that of what is called the $\Lambda$ -doubling (§88).

[Source: Quantum Mechanics, §87, Problem 3, English PDF p. 352.]

---
