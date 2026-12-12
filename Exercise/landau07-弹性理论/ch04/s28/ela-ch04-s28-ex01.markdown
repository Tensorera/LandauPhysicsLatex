## 题面

> [中文第 7 卷 · §28 · 第 1 题 · 原书 PDF 第 148 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s28-problems.tex) / [英文第 7 卷 · §28 · 第 1 题 · 原书 PDF 第 143 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s28-problems.tex)

求各向同性介质中两条平行螺型位错之间的作用力。取位错线平行于 $z$ 轴，定向矢量 $\boldsymbol\tau$ 取 $z$ 轴负方向。

## 解答

### 解题思路

以一条位错为轴写出它产生的环向剪切应力。将这项应力代入第二条位错的单位长度受力公式，叉积会把环向应力对应的力转到径向。

### 螺型位错的应力与相互作用力

将第一条位错放在 $z$ 轴上，记 $\boldsymbol b_1=b_1\boldsymbol e_z$、$\boldsymbol b_2=b_2\boldsymbol e_z$，其中 $b_1,b_2$ 可带符号。设 $r$ 为两条位错的距离，$\boldsymbol e_r$ 从第一条指向第二条。第一条位错的位移为 $u_z^{(1)}=b_1\varphi/(2\pi)$，所以第二条所在位置的剪切应力为

$$
\sigma_{\varphi z}^{(1)}=\frac{\mu}{r}\,\partial_\varphi u_z^{(1)}
=\frac{\mu b_1}{2\pi r}.
$$

依照这里的位错定向和伯格斯矢量约定，外应力张量 $\boldsymbol\sigma$ 作用在位错上的单位长度力为 $\boldsymbol f=\boldsymbol\tau\times(\boldsymbol\sigma\cdot\boldsymbol b)$。代入 $\boldsymbol\tau=-\boldsymbol e_z$，得到

$$
\boxed{
\boldsymbol f_{2\leftarrow1}
=\frac{\mu b_1 b_2}{2\pi r}\,\boldsymbol e_r.
}
$$

第一条所受力与此等大反向。力的大小为 $\mu|b_1b_2|/(2\pi r)$。当 $b_1b_2>0$ 时两条位错排斥，当 $b_1b_2<0$ 时两条位错吸引。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The force per unit length acting on one dislocation in the stress field due to the other dislocation is determined from formula (28.4), using the results of §27, Problem 2. It is a radial force of magnitude $f = \mu b_{1}b_{2} / 2\pi r$ . Dislocations of like sign $(b_{1}b_{2} > 0)$ repel, while those of unlike sign $(b_{1}b_{2} < 0)$ attract.

---
