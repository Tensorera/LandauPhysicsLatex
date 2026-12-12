## 题面

> [中文第 10 卷 · §14 · 第 4 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex) / [英文第 10 卷 · §14 · 第 4 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex)

两个容器由一根细长的圆管连通。容器内气体的温度相同，压强分别为 $P_1$ 和 $P_2$。求伴随管内泊肃叶流动、在两容器间传递的热流，即力热效应所产生的热流。

## 解答

### 解题思路

力热效应产生的沿壁热流由壁面切应力决定。对一段管内气体作轴向力平衡，即可把切应力直接写成压强梯度。

### 由壁面切应力求热流

设管半径为 $R$、长度为 $L$，轴向坐标 $x$ 从容器1指向容器2。记轴向速度为 $V(r)$，共同温度为 $T$，黏度为 $\eta$，热滑移系数为 $\mu$。沿用本节的线性近似，力热效应使每单位管壁周长产生的轴向热流为
$$
q'_{\rm surf}=T\mu\,\tau_{rx}(R),
\qquad
\tau_{rx}(R)=\left.\eta\frac{dV}{dr}\right|_{r=R}.
$$
绕管壁一周积分，得到所求热流率 $q'=2\pi Rq'_{\rm surf}$，其中正号表示流向容器2。

对长度为 $dx$ 的管内气体，压强产生的轴向力为 $-\pi R^2(dP/dx)\,dx$，管壁施加的切向力为 $2\pi R\tau_{rx}(R)\,dx$。稳态轴向力平衡给出
$$
2\pi R\tau_{rx}(R)=\pi R^2\frac{dP}{dx}.
$$
在小压差的线性阶，$dP/dx=(P_2-P_1)/L$，所以
$$
\boxed{
q'=\pi R^2 T\mu\,\frac{P_2-P_1}{L}
}.
$$
这里的 $q'$ 是由壁面剪切引起的附加热流率。若 $P_2>P_1$ 且 $\mu>0$，它从低压容器流向高压容器，方向与泊肃叶质量流相反。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to (14.14) and (14.16), the heat flux along the walls of the tube is

$$
q ^ {\prime} = 2 \pi R q _ {\text { out }} ^ {\prime} = 2 \pi R T \eta \mu d V / d r.
$$

From the condition of mechanical equilibrium of the liquid in a steady flow, we have

$$
2 \pi R \eta d V / d r = \pi R ^ {2} d P / d x = \pi R ^ {2} (P; - P _ {1}) / L.
$$

Hence, finally.

$$
q ^ {\prime} = \pi R ^ {2} T _ {\mu} (P _ {2} - P _ {1}) / L.
$$

---
