## 题面

> [中文第 6 卷 · §89 · 第 2 题 · 原书 PDF 第 398 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s89-problems.tex) / [英文第 6 卷 · §89 · 第 2 题 · 原书 PDF 第 348 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s89-problems.tex)

对热力学意义上的理想气体，设其比热容随温度变化。已知激波前、后的温度分别为 $T_1$ 和 $T_2$，求压强比 $p_2/p_1$。

## 解答

### 解题思路

即使比热容随温度变化，理想气体的比焓差仍可由两侧温度和定压比热容求出。先用激波守恒条件消去流速，再用理想气体状态方程把两个比容换成温度和压强，压强比便满足一个二次方程。

### 消去流速并求压强比

记 $V_i=1/\rho_i$ 为比容，$w_i=w(T_i)$ 为比焓，$j$ 为质量通量。在激波静止系中，法向流速为 $v_i=jV_i$。法向动量与能量守恒给出

$$
p_2-p_1=j^2(V_1-V_2),\qquad
w_2-w_1=\frac{j^2}{2}(V_1^2-V_2^2).
$$

将平方差分解，消去 $j^2(V_1-V_2)$，得到以比焓表示的雨果尼奥关系

$$
w_2-w_1=\frac12(p_2-p_1)(V_1+V_2).
\tag{1}
$$

令 $R$ 为摩尔气体常量，$\mu$ 为摩尔质量。理想气体有 $p_iV_i=RT_i/\mu$，且 $w_2-w_1=\int_{T_1}^{T_2}c_p(T)\,\mathrm dT$，其中 $c_p(T)$ 是单位质量的定压比热容。记 $r=p_2/p_1$，将比容代入式（1），得

$$
\begin{aligned}
\frac{2\mu}{R}(w_2-w_1)
&=(r-1)\left(T_1+\frac{T_2}{r}\right)\\
&=T_1r+(T_2-T_1)-\frac{T_2}{r}.
\end{aligned}
$$

定义无量纲量

$$
a=\frac{\mu(w_2-w_1)}{RT_1}-\frac{T_2-T_1}{2T_1},
$$

则 $r^2-2ar-T_2/T_1=0$。因为 $T_1,T_2>0$，平方根 $\sqrt{a^2+T_2/T_1}$ 大于 $|a|$，所以只有一个根满足压强比为正：

$$
\boxed{
\frac{p_2}{p_1}
=a+\sqrt{a^2+\frac{T_2}{T_1}},
\qquad
a=\frac{\mu}{RT_1}\int_{T_1}^{T_2}c_p(T)\,\mathrm dT
-\frac{T_2-T_1}{2T_1}.
}
$$

当 $T_2\to T_1$ 时，$a\to0$，压强比趋于 1。要由给定温度得到数值，还需知道该气体在这一温度区间内的定压比热容或比焓差。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For such a gas, we can say only that $w$ (like $\varepsilon$ ) is a function of temperature alone, and that $p, V$ and $T$ are related by the equation of state $pV = RT / \mu$ . Solving equation (85.9) for $p_2 / p_1$ , we obtain

$$
\frac {p _ {2}}{p _ {1}} = \frac {\mu}{R T _ {1}} \left(w _ {2} - w _ {1}\right) - \frac {T _ {2} - T _ {1}}{2 T _ {1}} + \sqrt {\left\{\left[ \frac {\mu \left(w _ {2} - w _ {1}\right)}{R T _ {1}} - \frac {T _ {2} - T _ {1}}{2 T _ {1}} \right] ^ {2} + \frac {T _ {2}}{T _ {1}} \right\}},
$$

where $w_{1}=w(T_{1}), w_{2}=w(T_{2})$ .

---
