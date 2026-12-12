## 题面

> [中文第 10 卷 · §15 · 第 10 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 10 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

两个平行平板相距 $L$，温度 $T_1$ 和 $T_2$ 几乎相等。板间稀薄气体的平均自由程 $l$ 满足 $L\ll l$，分子与平板碰撞时完全适应。用从板 2 指向板 1 的有符号热流密度 $q_{2\to1}=\kappa(T_2-T_1)/L$ 定义传热系数 $\kappa$，求其值。取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

由板 2 出射并到达板 1 的分子保留着板 2 温度下的出射分布。利用题 4 得到的每个过面分子的平均能量，求两股相向分子流的能流差，再按题设定义换算为 $\kappa$。

### 从分子能流求传热系数

板间碰撞可以忽略，因而射向板 1 的分子来自板 2，射向板 2 的分子来自板 1。两股分子流有相同的粒子通量 $\nu$，否则壁面会有净粒子交换。在线性近似下，设共同参考温度为 $T$，参考压强为 $P$，可用 $\nu=P/\sqrt{2\pi mT}$，其中 $m$ 为分子质量。题 4 给出的过面分子平均能量为 $E_{\rm flux}(T)=\bar\varepsilon(T)+T/2$，因此

$$
q_{2\to1}=\nu\left[E_{\rm flux}(T_2)-E_{\rm flux}(T_1)\right]
\simeq \frac{P}{\sqrt{2\pi mT}}\left(c_v+\frac12\right)(T_2-T_1),
$$

其中 $c_v=\mathrm d\bar\varepsilon/\mathrm dT$ 为每个分子的定容热容。比较 $q_{2\to1}=\kappa(T_2-T_1)/L$，得

$$
\boxed{\kappa=L\alpha_0
=\frac{PL}{\sqrt{2\pi mT}}\left(c_v+\frac12\right).}
$$

给定材料把 $\alpha_0(T_2-T_1)$ 称为从板 1 到板 2 的能流，文字方向与式子的符号相反。当 $T_2>T_1$ 时，正热流从板 2 指向板 1。固定温差时，自由飞行所传递的热流在线性近似下与 $L$ 无关，因此按单位温度梯度定义的 $\kappa$ 正比于 $L$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With complete accommodation, the molecules incident on plate 1 have an equilibrium distribution with temperature $T_{2}$ . The energy flux from plate 1 to plate 2 is therefore $q = \alpha_0(T_2 - T_1)$ . Taking $\alpha_0$ from Problem 4 and determining $\kappa$ from (15.13), we find

$$
\kappa = \alpha_ {0} L = \frac {P L}{\sqrt {(2 \pi m T)}} (c _ {\mathrm{r}} + \frac {1}{2}),
$$

in accordance with the estimate (15.14).

---
