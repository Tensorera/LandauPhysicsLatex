## 题面

> [中文第 6 卷 · §141 · 第 2 题 · 原书 PDF 第 609 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex) / [英文第 6 卷 · §141 · 第 2 题 · 原书 PDF 第 543 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex)

氦 II 中有一块保持静止的平板，板的温度作周期性变化。与上一题一样，求它向外发射的第一声与第二声的强度比。两列声波均沿垂直于板面的方向传播。

## 解答

### 解题思路

静止板不允许质量穿过，所以两列出射波的质量流在板面必须相消。第二声仅通过热膨胀带有少量质量流，用这个小量就能求出伴随的第一声强度。

### 用不透流条件确定振幅比

记 $V=(\rho_{\mathrm s}v_{\mathrm s}+\rho_{\mathrm n}v_{\mathrm n})/\rho$ 为质量平均速度，$W=v_{\mathrm n}-v_{\mathrm s}$ 为相对速度。$\rho_{\mathrm s}$、$\rho_{\mathrm n}$ 和 $\rho$ 分别为超流分量、正常分量及总密度。取板面为 $x=0$，两列向外行波的板面振幅满足

$$
j(0,t)=0\qquad\Longrightarrow\qquad V_1+V_2=0.
$$

这里用 $\beta$ 表示体膨胀系数，$s$ 表示单位质量的熵，$T$ 表示参考温度，$c$ 表示单位质量定压比热。在小热膨胀、$u_2\ll u_1$ 的近似下，由第二声的质量和动量方程 $\rho'_2=p'_2/u_2^2$，结合热力学关系

$$
\rho'_2=\left(\frac{\partial\rho}{\partial p}\right)_T p'_2-\rho\beta T'_2
$$

可知，在 $1/u_2^2$ 相比 $(\partial\rho/\partial p)_T\simeq 1/u_1^2$ 占主导时，有 $p'_2\simeq-\rho\beta u_2^2T'_2$。再用 $p'_2=\rho u_2V_2$ 和超流方程给出的 $sT'_2=(\rho_{\mathrm n}/\rho)u_2 W_2$，得到

$$
\frac{V_2}{W_2}\simeq-\frac{\rho_{\mathrm n}}{\rho}\frac{\beta u_2^2}{s}.
$$

板的温度振幅决定发射波的绝对振幅，强度比只需以上质量流条件。若以两列波的超流速度振幅 $A_i$ 比较，则 $A_1\simeq V_1$、$A_2\simeq-(\rho_{\mathrm n}/\rho)W_2$，故

$$
\left|\frac{A_2}{A_1}\right|\simeq\frac{s}{|\beta|u_2^2}.
$$

### 强度比

平面行波的平均能流为 $I_i=(u_i/2)(\rho V_i^2+\rho_{\mathrm s}\rho_{\mathrm n}W_i^2/\rho)$。第一声取同向运动项，第二声取相对运动项。由 $|V_1|=|V_2|$ 得

$$
\frac{I_2}{I_1}
\simeq\frac{u_2}{u_1}\frac{\rho_{\mathrm s}\rho_{\mathrm n}}{\rho^2}
\left|\frac{W_2}{V_2}\right|^2
=\frac{u_2}{u_1}\frac{\rho_{\mathrm s}}{\rho_{\mathrm n}}
\frac{s^2}{\beta^2u_2^4}.
$$

利用忽略热膨胀时的第二声速 $u_2^2\simeq(\rho_{\mathrm s}/\rho_{\mathrm n})Ts^2/c$，得到

$$
\boxed{
\frac{I_2}{I_1}\simeq\frac{c}{T\beta^2u_1u_2},
\qquad
\frac{I_1}{I_2}\simeq\frac{T\beta^2u_1u_2}{c}
}.
$$

温度振荡主要激发第二声。在 $\beta\to 0$ 时，第一声的强度趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It is sufficient to use the boundary condition $j = 0$ , which must hold at a fixed surface. This gives $\rho_s(A_1 + A_2) + \rho_n(a_1A_1 + a_2A_2) = 0$ , whence

$$
\left| A _ {2} / A _ {1} \right| = \left(\rho_ {n} a _ {1} + \rho_ {s}\right) / \left(\rho_ {n} a _ {2} + \rho_ {s}\right) \cong s / \beta u _ {2} ^ {2}.
$$

The ratio of intensities is found to be $I_{2}/I_{1}=c/T\beta^{2}u_{1}u_{2}$ . This is very large.

---
