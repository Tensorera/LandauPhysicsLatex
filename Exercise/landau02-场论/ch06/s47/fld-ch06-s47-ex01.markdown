## 题面

> [中文第 2 卷 · §47 · 第 1 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s47-problems.tex) / [英文第 2 卷 · §47 · 第 1 题 · 原书 PDF 第 124 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s47-problems.tex)

一束平面电磁波入射到壁面并发生反射，能量反射系数为 $R$。求作用在壁上单位面积的力。

## 解答

### 解题思路

平面波携带的动量沿传播方向，壁面所受的力等于入射波送入的动量减去反射波带走的动量。镜面反射使传播方向的法向分量反号，切向分量保持原方向，因此两个方向的动量收支不同。

### 计算法向与切向动量通量

设 $\boldsymbol N$ 为指向壁内的单位法矢，$\boldsymbol t$ 为沿入射波在壁面上投影方向的单位切矢，$\theta$ 为入射方向与 $\boldsymbol N$ 的夹角。入射和反射波的传播方向分别为

$$
\boldsymbol n=\boldsymbol N\cos\theta+\boldsymbol t\sin\theta,\qquad
\boldsymbol n'=-\boldsymbol N\cos\theta+\boldsymbol t\sin\theta.
$$

设两波的平均能量密度分别为 $W$ 和 $W'$。在壁外同一介质中，镜面反射的入射角和反射角相同，因此按能量通量定义的反射系数满足 $W'=RW$。对真空中的平面波，能流密度为 $cW\boldsymbol n$，动量密度为 $W\boldsymbol n/c$。每单位壁面积、每单位时间送入的入射动量为 $W\cos\theta\,\boldsymbol n$，反射波带走的动量为 $W'\cos\theta\,\boldsymbol n'$。若壁面吸收未反射的部分，则壁所受的平均力为

$$
\begin{aligned}
\boldsymbol f
&=W\cos\theta\,\boldsymbol n-W'\cos\theta\,\boldsymbol n'\\
&=(W+W')\cos^2\theta\,\boldsymbol N
 +(W-W')\sin\theta\cos\theta\,\boldsymbol t.
\end{aligned}
$$

故法向光压和沿入射投影方向的切向力为

$$
\boxed{
f_{\mathrm N}=W(1+R)\cos^2\theta,\qquad
f_t=W(1-R)\sin\theta\cos\theta.
}
$$

若用麦克斯韦应力张量 $\sigma_{ij}$ 表示同一动量收支，按 $T^{ij}=-\sigma_{ij}$ 的约定，动量通量应写为 $-\sigma_{ij}N_j$。材料中英文的应力式符号不同，上述结果采用指向壁内的法向和这一应力约定。

完全反射时 $R=1$，切向力为零，法向光压为 $2W\cos^2\theta$。若壁后还有透射波，求整面壁的净受力还须扣除透射波带走的动量通量，仅凭 $R$ 无法确定该项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The force f acting on unit area of the wall is given by the flux of momentum through this area, i.e., it is the vector with components

$$
f _ {\alpha} = \sigma_ {\alpha \beta} N _ {\beta} + \sigma_ {\alpha \beta} ^ {\prime} N _ {\beta},
$$

where N is the vector normal to the surface of the wall, and $\sigma_{\alpha\beta}$ and $\sigma_{\alpha'\beta}'$ are the components of the energy-momentum tensors for the incident and reflected waves. Using (47.6), we obtain:

$$
\mathbf {f} = W \mathbf {n} (\mathbf {N} \cdot \mathbf {n}) + W ^ {\prime} \mathbf {n} ^ {\prime} (\mathbf {N} \cdot \mathbf {n} ^ {\prime}).
$$

From the definition of the reflection coefficient, we have: $W' = RW$ . Also introducing the angle of incidence $\theta$ (which is equal to the reflection angle) and writing out components, we find the normal force (“light pressure”)

$$
f _ {N} = W (1 + R) \cos^ {2} \theta
$$

and the tangential force

$$
f _ {t} = W (1 - R) \sin \theta \cos \theta .
$$

[Source: The Classical Theory of Fields, §47, Problem 1, English PDF p. 124.]

---
