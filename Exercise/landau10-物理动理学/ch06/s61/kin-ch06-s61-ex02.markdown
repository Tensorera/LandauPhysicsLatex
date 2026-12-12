## 题面

> [中文第 10 卷 · §61 · 第 2 题 · 原书 PDF 第 263 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch06-ex-s61-problems.tex)

在与条件（61.12）相反的情形下，研究具有热速度展宽的电子束的稳定性。这里考虑热展宽已使冷束分支的近似失效的情形。

## 解答

### 解题思路

速度展宽显著时，考察少量束电子如何改变背景朗缪尔波的增长率。背景电子在相速度处产生朗道阻尼，束电子则可能在其漂移麦克斯韦分布的上升侧向波供能。比较这两项即可确定不稳定区。

### 背景波的频率与束的共振响应

记 $k=|\boldsymbol k|$，$q=\boldsymbol k\cdot\boldsymbol V$，背景与束的电子等离子体频率分别为 $\Omega_e,\Omega'_e$，沿波矢的一维热速度分别为 $v_{Te},v'_{Te}$。取背景静止系，并把两群电子各自的速度分布取为麦克斯韦分布。束的热频宽为 $kv'_{Te}$。在热展宽主导的情况下，冷束介电响应中的二阶极点被速度积分取代，原先的冷束分支不再作为弱阻尼分支出现。

对稀束，若实频移可忽略，且 $kv_{Te}\ll\Omega_e$，背景的正频朗缪尔波满足

$$
\omega_r\simeq
\Omega_e\left[1+\frac32\left(\frac{kv_{Te}}{\Omega_e}\right)^2\right].
$$

在共振附近，把束当作小扰动还要求束引起的频移小于其热频宽。束的介电响应量级为 $\Omega_e^{\prime 2}/(kv'_{Te})^2$，背景介电函数的频率导数约为 $2/\Omega_e$，故这一要求在量级上是 $\Omega_e\Omega_e^{\prime 2}/(kv'_{Te})^3\ll1$。

### 增长率和不稳定条件

写 $\omega=\omega_r+i\gamma$，取 $\gamma>0$ 表示增长。中心平行速度为 $U$、热速度为 $v_T$、等离子体频率为 $\Omega$ 的麦克斯韦组分，对纵向介电函数的虚部贡献为

$$
\varepsilon_{\rm im}
=\sqrt{\frac{\pi}{2}}\,
\frac{\Omega^2(\omega_r-kU)}{(kv_T)^3}
\exp\!\left[-\frac{(\omega_r-kU)^2}{2(kv_T)^2}\right].
$$

背景取 $U=0$，束取 $kU=q$。令 $\delta=q-\omega_r$，利用 $\gamma=-\varepsilon_{\rm im}/(\partial\varepsilon_{\rm re}/\partial\omega)$，在背景主导的近似下得到

$$
\boxed{
\gamma\simeq\sqrt{\frac{\pi}{8}}\,\Omega_e
\left[
-\frac{\omega_r\Omega_e^2}{(kv_{Te})^3}
e^{-\omega_r^2/[2(kv_{Te})^2]}
+\frac{\Omega_e^{\prime 2}\delta}{(kv'_{Te})^3}
e^{-\delta^2/[2(kv'_{Te})^2]}
\right].
}
$$

方括号中的量无量纲。题给材料的式（2）缺少使 $\gamma$ 具有频率量纲的因子，在这里的近似下该因子为 $\Omega_e$。

对正频波，第一项始终给出阻尼。束提供增长必须满足 $\delta>0$，即 $\boldsymbol k\cdot\boldsymbol V>\omega_r$，并且其贡献须超过背景阻尼：

$$
\frac{\Omega_e^{\prime 2}\delta}{(kv'_{Te})^3}
e^{-\delta^2/[2(kv'_{Te})^2]}
>
\frac{\omega_r\Omega_e^2}{(kv_{Te})^3}
e^{-\omega_r^2/[2(kv_{Te})^2]}.
$$

等号给出该近似下的稳定边界。当束密度足以压过指数小的背景阻尼时，可忽略右侧对应的阻尼项。在其他参数固定、只改变失谐时，束的驱动因子 $\delta e^{-\delta^2/[2(kv'_{Te})^2]}$ 在 $\delta=kv'_{Te}$ 处取得最大值。相应增长率为 $\sqrt{\pi/(8\exp(1))}\,\Omega_e\Omega_e^{\prime 2}/(kv'_{Te})^2$，正比于束电子数密度。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 在所规定条件下, 振荡谱中束分支不存在. 至于等离体振荡的主要分支, 则小密度束的存在对其频率的实部影响很小, 后者 (在 $kv_{Te} << \Omega_{c}$ 时) 仍然由公式 (32.5) 给出:

$$
\omega = \Omega_ {\mathrm{e}} \left[ 1 + \frac {3}{2} \left(\frac {k v _ {T \mathrm{e}}}{\Omega_ {\mathrm{e}}}\right) ^ {2} \right].
$$

而阻尼率 $\gamma$ 由等离体本身的阻尼率和由束的阻尼率之和给出. 根据(31.7)我们有

$$
\begin{array}{r l} \gamma = & \sqrt {\frac {\pi}{8}} \left[ - \frac {\omega \Omega_ {e} ^ {2}}{\left(k v _ {T e}\right) ^ {3}} \exp \left(- \frac {\omega^ {2}}{2 \left(k v _ {T e}\right) ^ {2}}\right) - \right. \\ & \left. - \frac {\Omega_ {e} ^ {\prime 2} (\omega - k \cdot V)}{\left(k v _ {T e} ^ {\prime}\right) ^ {3}} \exp \left(- \frac {(\omega - k \cdot V) ^ {2}}{2 \left(k v _ {T e} ^ {\prime}\right) ^ {2}}\right) \right]. \end{array}\tag{2}
$$

不稳定性区域由条件 $\gamma (k) > 0$ 确定．为此在所有情况下必须有 $k\cdot V > \omega$ ，最大增长率将是在 $\delta \equiv k\cdot V - \omega \lesssim kv_{Te}^{\prime}$ .在这个范围，(2)中第一项是指数式小（由于 $\Omega_{e} >> kv_{Te}$ )因而可以忽略（仅当 $N_{e}^{\prime}$ 不太小时）．于是阻尼率 $\gamma$ 将仅由第二项给出：我们注意到，它正比于束密度 $N_{e}^{\prime}$

---
