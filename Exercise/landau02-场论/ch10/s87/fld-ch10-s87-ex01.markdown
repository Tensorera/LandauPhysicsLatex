## 题面

> [中文第 2 卷 · §87 · 第 1 题 · 原书 PDF 第 288 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s87-problems.tex) / [英文第 2 卷 · §87 · 第 1 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s87-problems.tex)

从最小作用量原理 $S=-mc\int\mathrm ds$（87.1）出发，推导有质量粒子在给定引力场中的运动方程（87.3）。

## 解答

### 解题思路

作用量中的线元 $\mathrm ds$ 同时依赖度规所在的位置和轨迹的切向量，变分时两处都要展开。把含 $\mathrm d(\delta x^i)/\mathrm ds$ 的项分部积分，就能由任意的 $\delta x^i$ 读出运动方程。

### 变分并整理为测地线方程

取度规号差为 $(+,-,-,-)$，沿类时世界线有 $\mathrm ds^2=g_{ik}\,\mathrm dx^i\mathrm dx^k$。令 $u^i=\mathrm dx^i/\mathrm ds$，并记 $\partial_l=\partial/\partial x^l$。变分时固定度规场和轨迹的两个端点。由 $g_{ik}=g_{ki}$ 得

$$
2\,\mathrm ds\,\delta(\mathrm ds)
=(\partial_l g_{ik})\delta x^l\,\mathrm dx^i\mathrm dx^k
+2g_{ik}\,\mathrm dx^i\,\mathrm d(\delta x^k).
$$

代入作用量的变分，再对第二项分部积分。由于端点处 $\delta x^k=0$，边界项消失。把第二项的求和指标 $k$ 改记为 $l$，便有

$$
\begin{aligned}
\delta S
&=-mc\int\left(
  \frac12\partial_l g_{ik}\,u^iu^k\delta x^l
  +g_{ik}u^i\frac{\mathrm d(\delta x^k)}{\mathrm ds}
  \right)\mathrm ds\\
&=-mc\int\left(
  \frac12\partial_l g_{ik}\,u^iu^k
  -\frac{\mathrm d}{\mathrm ds}(g_{il}u^i)
  \right)\delta x^l\,\mathrm ds.
\end{aligned}
$$

令任意变分 $\delta x^l$ 的系数为零。沿轨迹有 $\mathrm dg_{il}/\mathrm ds=u^k\partial_k g_{il}$，而 $u^iu^k$ 对 $i,k$ 对称，因此

$$
\begin{aligned}
0
&=\frac{\mathrm d}{\mathrm ds}(g_{il}u^i)
-\frac12\partial_l g_{ik}\,u^iu^k\\
&=g_{il}\frac{\mathrm du^i}{\mathrm ds}
+\frac12\left(\partial_k g_{il}+\partial_i g_{kl}
-\partial_l g_{ik}\right)u^iu^k.
\end{aligned}
$$

第二项括号中的系数是第一类克里斯托夫符号 $\Gamma_{l,ik}=\tfrac12(\partial_k g_{il}+\partial_i g_{kl}-\partial_l g_{ik})$。乘以逆度规 $g^{jl}$，利用 $g^{jl}g_{il}=\delta^j_i$，得到（87.3）

$$
\boxed{
\frac{\mathrm du^j}{\mathrm ds}+\Gamma^j{}_{ik}u^iu^k=0,
\qquad
\Gamma^j{}_{ik}=g^{jl}\Gamma_{l,ik}.
}
$$

在惯性直角坐标中，若度规分量为常数，克里斯托夫符号为零，方程给出 $u^j$ 恒定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We have:

$$
\delta d s ^ {2} = 2 d s \delta d s = \delta (g _ {i k} d x ^ {i} d x ^ {k}) = d x ^ {i} d x ^ {k} \frac {\partial g _ {i k}}{\partial x ^ {l}} \delta x ^ {l} + 2 g _ {i k} d x ^ {i} d \delta x ^ {k}.
$$

Therefore

$$
\begin{array}{r l} \delta S & = - m c \int \left\{\frac {1}{2} \frac {d x ^ {i}}{d s} \frac {d x ^ {k}}{d s} \frac {\partial g _ {i k}}{\partial x ^ {l}} \delta x ^ {l} + g _ {i k} \frac {d x ^ {i}}{d s} \frac {d \delta x ^ {k}}{d s} \right\} d s \\ & = - m c \int \left\{\frac {1}{2} \frac {d x ^ {i}}{d s} \frac {d x ^ {k}}{d s} \frac {\partial g _ {i k}}{\partial x ^ {l}} \delta x ^ {l} - \frac {d}{d s} \left(g _ {i k} \frac {d x ^ {i}}{d s}\right) \delta x ^ {k} \right\} d s \end{array}
$$

(in integrating by parts, we use the fact that $\delta x^{k}=0$ at the limits). In the second term in the integral, we replace the index k by the index l. We then find, by equating to zero the coefficient of the arbitrary variation $\delta x^{l}$ :

$$
\frac {1}{2} u ^ {i} u ^ {k} \frac {\partial g _ {i k}}{\partial x ^ {l}} - \frac {d}{d s} (g _ {i l} u ^ {i}) = \frac {1}{2} u ^ {i} u ^ {k} \frac {\partial g _ {i k}}{\partial x ^ {l}} - g _ {i l} \frac {d u ^ {i}}{d s} - u ^ {i} u ^ {k} \frac {\partial g _ {i l}}{\partial x ^ {k}} = 0.
$$

Noting that the third term can be written as

$$
- \frac {1}{2} u ^ {i} u ^ {k} \left(\frac {\partial g _ {i l}}{\partial x ^ {k}} + \frac {\partial g _ {k l}}{\partial x ^ {i}}\right),
$$

and introducing the Christoffel symbols $\Gamma_{l,ik}$ in accordance with (86.2), we have:

$$
g _ {i l} \frac {d u ^ {i}}{d s} + \Gamma_ {l, i k} u ^ {i} u ^ {k} = 0.
$$

Equation (87.3) is obtained from this by raising the index l.

[Source: The Classical Theory of Fields, §87, Problem 1, English PDF p. 258.]

---
