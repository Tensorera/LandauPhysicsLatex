## 题面

> [中文第 10 卷 · §61 · 第 3 题 · 原书 PDF 第 263 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch06-ex-s61-problems.tex) / [英文第 10 卷 · §61 · 第 2 题 · 原书 PDF 第 277 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch06-ex-s61-problems.tex)

在双温等离子体 $T_e\gg T_i$ 中，电子组分以宏观速度 $\boldsymbol V$ 相对于离子运动，且 $V\ll v_{Te}$。研究其中离子声波的稳定性。

## 解答

### 解题思路

在离子静止系中，电子漂移远小于电子热速度，电子仍近似提供静态屏蔽，因此可以先求通常的离子声频率。电子朗道项的符号由电子静止系中的频率 $\omega_r-\boldsymbol k\cdot\boldsymbol V$ 决定，再与离子阻尼比较即可找出增长条件。

### 离子声波的实频率

记电子和离子质量分别为 $m,M$，离子电荷为 $ze$，热速度为 $v_{Te}=\sqrt{T_e/m}$、$v_{Ti}=\sqrt{T_i/M}$。以 $a_e=\sqrt{T_e/(4\pi N_e e^2)}$ 表示电子德拜长度，$\Omega_i=\sqrt{4\pi N_i z^2e^2/M}$ 表示离子等离子体频率。令 $k=|\boldsymbol k|$，$q=\boldsymbol k\cdot\boldsymbol V$。在离子声近似 $|\omega_r-q|\ll kv_{Te}$、$\omega_r\gg kv_{Ti}$ 下，纵向介电函数的实部为

$$
\varepsilon_{\rm re}\simeq
1+\frac{1}{k^2a_e^2}-\frac{\Omega_i^2}{\omega_r^2}.
$$

由准中性条件 $N_e=zN_i$ 得 $\Omega_i^2a_e^2=zT_e/M$。取正频根，则

$$
\boxed{
\frac{\omega_r}{k}
=\sqrt{\frac{zT_e}{M}}\,
\frac{1}{\sqrt{1+k^2a_e^2}}.
}
$$

因此，虽然 $V\ll v_{Te}$，电子漂移沿波矢的分量仍可能超过离子声波的相速度。

### 电子驱动与离子阻尼

电子在自己的静止系中响应的频率为 $\omega_r-q$。对漂移麦克斯韦分布，在 $|\omega_r-q|\ll kv_{Te}$ 时，

$$
\varepsilon_{{\rm im},e}
\simeq \sqrt{\frac{\pi}{2}}\frac{1}{k^2a_e^2}
\frac{\omega_r-q}{kv_{Te}}.
$$

用 $\partial\varepsilon_{\rm re}/\partial\omega=2\Omega_i^2/\omega_r^3$ 计算电子对增长率的贡献，并代入实频色散关系，得到

$$
\boxed{
\gamma_e
=-\frac{\varepsilon_{{\rm im},e}}{\partial\varepsilon_{\rm re}/\partial\omega}
=(q-\omega_r)\sqrt{\frac{\pi zm}{8M}}\,
(1+k^2a_e^2)^{-3/2}.
}
$$

题给材料的式（4）是 $ka_e\ll1$ 时的形式。若实频率保留有限德拜长度修正，增长率也应保留上式中的因子。

离子在所选参考系中没有漂移，其麦克斯韦分布给出阻尼。在同一近似下，

$$
\gamma_i\simeq
-\sqrt{\frac{\pi}{8}}\,
\omega_r\left(\frac{\omega_r}{kv_{Ti}}\right)^3
\exp\!\left[-\frac{\omega_r^2}{2k^2v_{Ti}^2}\right].
$$

通常离子项指数小，忽略它时，不稳定条件为 $\boldsymbol k\cdot\boldsymbol V>\omega_r$。若 $\theta$ 是波矢与漂移速度的夹角，则要求 $V\cos\theta>\omega_r/k$，因此首先必须有 $V>\omega_r/k$。在阈值附近，电子贡献随 $q-\omega_r$ 趋于零，此时实际增长须满足

$$
(q-\omega_r)\sqrt{\frac{\pi zm}{8M}}\,
(1+k^2a_e^2)^{-3/2}>|\gamma_i|.
$$

若波数增大到相速度与 $v_{Ti}$ 可比，离子阻尼便不能按指数小量处理，上述弱阻尼离子声近似也随之失效。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the condition $V \leq v_{\mathrm{H}}$ , the directed motion of the electrons has little effect on the dispersion relation for the ion-sound waves, which is again given by (33.4):

$$
\frac {\omega}{k} = \left(\frac {z T _ {r}}{M}\right) ^ {1 / 2} \frac {1}{(1 + k ^ {2} a _ {r} ^ {2}) ^ {1 / 2}}\tag{2}
$$

The electronic part of the damping rate is found from (33,6) by the change (61.4):

$$
\gamma = (\mathbf {k} \cdot \mathbf {V} - \omega) (\pi z m / 8 M) ^ {1 / 2}\tag{3}
$$

The instability condition is $k \cdot V > \omega$ ; for this to be so, we must always have $V \sim \omega / k$ . Near the instability limit, the factor $k \cdot V - \omega$ in (3) is small, and it may then be necessary to take account in $\gamma$ of the ionic part of the damping, which in ordinary conditions is small.

---
