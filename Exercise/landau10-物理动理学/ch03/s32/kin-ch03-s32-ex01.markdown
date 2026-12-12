## 题面

> [中文第 10 卷 · §32 · 第 1 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s32-problems.tex) / [英文第 10 卷 · §32 · 第 1 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s32-problems.tex)

确定无外磁场的麦克斯韦等离体中横振荡的色散关系。采用高斯单位制。

## 解答

### 解题思路

麦克斯韦方程把横向色散问题归结为 $\omega^2\varepsilon_t=c^2k^2$。高频时用横向电容率的惯性项，低频时则保留随 $1/\omega$ 增长的因果响应，再检查求出的频率是否满足各自的近似条件。

### 高频横向电磁波

取扰动为 $\exp(\mathrm{i}\boldsymbol k\cdot\boldsymbol r-\mathrm{i}\omega t)$。横波满足 $\boldsymbol k\cdot\boldsymbol E=0$，由法拉第定律和含位移电流的安培定律得

$$
c^2k^2=\omega^2\varepsilon_t(\omega,k).
$$

记 $\Omega_{\mathrm e}^2=4\pi N_{\mathrm e}e^2/m$、$v_{T\mathrm e}=\sqrt{T_{\mathrm e}/m}$。当 $|\omega|\gg kv_{T\mathrm e}$ 时，电子电容率的主项为 $\varepsilon_t\simeq1-\Omega_{\mathrm e}^2/\omega^2$。在电子主导近似下，

$$
\boxed{\omega^2\simeq c^2k^2+\Omega_{\mathrm e}^2.}
$$

若保留离子的高频惯性响应，右侧还应加上 $\Omega_{\mathrm i}^2$。对非相对论性热速 $v_{T\mathrm e}\ll c$，上述高频排序在整个电磁波分支上都适用，有限热速仍会带来高阶色散修正。该分支的相速度高于 $c$，实际粒子无法满足 $v_z=\omega/k$，因而没有朗道阻尼。若把非相对论麦克斯韦分布形式上延伸到任意速率，则会算出一个指数小的虚部，其共振粒子落在超光速的延伸尾部。

### 低频长波的非周期衰减

在电子主导近似和 $|\omega|\ll kv_{T\mathrm e}$ 下，将因果电容率从实频轴按朗道规则延拓到复频率。记 $a_{\mathrm e}=v_{T\mathrm e}/\Omega_{\mathrm e}$，电子响应的最低阶形式为

$$
\varepsilon_t\simeq
1-\frac{1}{(ka_{\mathrm e})^2}
+\frac{\mathrm{i}}{\omega}\sqrt{\frac{\pi}{2}}\,
\frac{\Omega_{\mathrm e}^2}{k v_{T\mathrm e}}.
$$

代入横波方程，当 $|\omega|/(kv_{T\mathrm e})$ 足够小时，$\omega^2\varepsilon_t$ 的主项是正比于 $\omega$ 的项。因此

$$
c^2k^2\simeq
\mathrm{i}\omega\sqrt{\frac{\pi}{2}}\,
\frac{\Omega_{\mathrm e}^2}{k v_{T\mathrm e}},
\qquad
\boxed{
\omega\simeq-\mathrm{i}\sqrt{\frac{2}{\pi}}\,
\frac{k^3c^2v_{T\mathrm e}}{\Omega_{\mathrm e}^2}.
}
$$

此根满足 $|\omega|/(kv_{T\mathrm e})\simeq\sqrt{2/\pi}\,(kc/\Omega_{\mathrm e})^2$。因此电子低频展开所需的长波条件是 $kc\ll\Omega_{\mathrm e}$。材料所列 $ka_{\mathrm e}\ll1$ 在 $v_{T\mathrm e}\ll c$ 时单独不足以保证这一条件。若在固定非零离子温度下取足够长的波，两种组分均可作低频展开，此时将上式中的 $\Omega_{\mathrm e}^2/v_{T\mathrm e}$ 换成 $\Omega_{\mathrm e}^2/v_{T\mathrm e}+\Omega_{\mathrm i}^2/v_{T\mathrm i}$ 即可保留离子贡献。频率为负纯虚数，扰动随时间衰减且无周期振荡，因而该低频分支没有传播波。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For transverse waves, the dispersion relation is given by $\omega^2 = c^2 k^2 / \epsilon_t$ . The high-frequency oscillations ( $\omega > k v_{1e}$ ) correspond to ordinary electromagnetic waves. With $\epsilon_t$ from (31.9) (see also §31, Problem 2) we find

$$
\omega^ {2} = c ^ {2} k ^ {2} + \Omega_ {e} ^ {2},
$$

This is valid for any k; there is no Landau damping, as already noted at the end of §31.

For low-frequency oscillations $(\omega < k r_{1r})$ , the movement of the ions is again unimportant. For long waves $(k a_{r} < 1)$ , the principal term in the dispersion relation is

$$
\omega = - i \sqrt {\frac {2}{\pi}} \frac {k ^ {3} c ^ {2} v _ {T e}}{\Omega_ {e} ^ {2}};
$$

the purely imaginary value of $\omega$ denotes aperiodic damping, so that wave propagation cannot occur.

---
