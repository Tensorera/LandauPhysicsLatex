## 题面

> [中文第 6 卷 · §79 · 第 2 题 · 原书 PDF 第 361 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex) / [英文第 6 卷 · §79 · 第 2 题 · 原书 PDF 第 316 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex)

求声波在圆柱形管道中传播时的吸收系数。设管道半径为 $R$，考察沿管轴传播的平面声模，沿用上一题的刚性、恒温壁面条件，计算管壁黏性和热传导所产生的主要吸收。

## 解答

### 解题思路

轴向速度在管壁处是切向速度，可直接用黏性和热边界层的耗散积分。先用周长把单位壁面积的损耗换成单位管长的损耗，再与整个截面输运的能流比较。

### 单位管长的耗散与轴向能流

设角频率为 $\omega$，气体的平衡密度、声速和温度为 $\rho,c,T$，运动黏度和热扩散率为 $\nu,\chi$。记 $\eta=\rho\nu$，$\varkappa=\rho c_p\chi$。取壁面两种扩散层的厚度 $\delta_\nu=\sqrt{2\nu/\omega}$ 和 $\delta_\chi=\sqrt{2\chi/\omega}$ 都远小于 $R$，因此计算层内梯度时可把壁面局部视为平面。

设边界层外的轴向速度复振幅为 $U$。单个行波的声压振幅为 $\rho cU$，故温度振幅为

$$
\Theta=\frac{T\beta}{\rho c_p}\rho cU.
$$

此处外部速度和温度来自一个行波，直接以 $U,\Theta$ 代入耗散积分。使用 $T\beta^2c^2/c_p=c_p/c_v-1$，单位壁面积的平均耗散功率为

$$
\begin{aligned}
\mathcal D
&=\frac{\eta|U|^2}{2\delta_\nu}
+\frac{\varkappa|\Theta|^2}{2T\delta_\chi}\\
&=\frac{\rho|U|^2}{2}\sqrt{\frac{\omega}{2}}
\left[\sqrt{\nu}+\sqrt{\chi}\left(\frac{c_p}{c_v}-1\right)\right].
\end{aligned}
$$

单位管长的壁面面积为 $2\pi R$，因此单位管长损耗为 $2\pi R\mathcal D$。以近似均匀的截面声场计算，平均轴向能流为

$$
\mathcal P=\pi R^2\frac{\rho c|U|^2}{2}.
$$

### 振幅吸收系数

以 $|U(x)|=|U(0)|e^{-\gamma x}$ 定义振幅吸收系数 $\gamma$。能流正比于 $|U|^2$，所以 $-\mathrm d\mathcal P/\mathrm dx=2\gamma\mathcal P$。将能流的减少量等同于管壁耗散，得

$$
\boxed{
\gamma
=\frac{2\pi R\mathcal D}{2\mathcal P}
=\frac{\sqrt{\omega}}{\sqrt{2}\,Rc}
\left[\sqrt{\nu}+\sqrt{\chi}\left(\frac{c_p}{c_v}-1\right)\right].
}
$$

英文 OCR 将 $Rc$ 和热力学因子误置于根号内。周长与截面积之比给出 $1/R$，能流中的声速给出 $1/c$，而热耗散中的 $c_p/c_v-1$ 来自温度振幅的平方。所得 $\gamma$ 的量纲为长度的倒数。若用能流本身的指数衰减定义吸收系数，则该系数为 $2\gamma$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The main contribution to the absorption is due to the presence of the walls. The absorption coefficient $\gamma$ is equal to the energy dissipated at the walls per unit time and per unit length of the pipe, divided by twice the total energy flux through a cross-section of the pipe. A calculation similar to that given in Problem 1 leads to the result

$$
\gamma = \frac {\sqrt {\omega}}{\sqrt {2 R c}} \left[ \sqrt {\nu} + \sqrt {\chi \left(\frac {c _ {p}}{c _ {v}} - 1\right)} \right],
$$

where R is the radius of the pipe.

---
