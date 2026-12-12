## 题面

> [中文第 8 卷 · §89 · 第 1 题 · 原书 PDF 第 399 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s89-problems.tex) / [英文第 8 卷 · §89 · 第 1 题 · 原书 PDF 第 323 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s89-problems.tex)

对于同一倒易介质系统中的两个局域辐射源，推导电四极子辐射源的倒易定理和磁偶极子辐射源的倒易定理。

## 解答

### 解题思路

从两个外加电流与对方辐射电场的反应积分相等出发。电偶极项为零时，展开到电场的一阶空间梯度，再将电流的一阶矩分成对称和反对称两部分，分别联系到电四极矩与磁偶极矩。

### 电流源的倒易积分

用高斯单位制，取时间因子 $e^{-\mathrm{i}\omega t}$。设 $\boldsymbol{j}_1,\boldsymbol{j}_2$ 是位于两个互不重叠小区域中的外加电流，$\boldsymbol{E}_a,\boldsymbol{H}_a,\boldsymbol{B}_a$ 为源 $a$ 单独激发的场，$a=1,2$。介质的介电与磁导张量满足倒易对称性，两组场采用相同的边界条件。

由麦克斯韦方程及介质张量的对称性，

$$
\nabla\cdot
(\boldsymbol{E}_1\times\boldsymbol{H}_2
-\boldsymbol{E}_2\times\boldsymbol{H}_1)
=\frac{4\pi}{c}
(\boldsymbol{j}_2\cdot\boldsymbol{E}_1
-\boldsymbol{j}_1\cdot\boldsymbol{E}_2).
$$

例如，在开放系统中，两组场都满足向外辐射条件时，围住两源的无穷远表面上的反对称通量相消。积分得到

$$
\int \boldsymbol{j}_1\cdot\boldsymbol{E}_2\,\mathrm{d}V
=\int \boldsymbol{j}_2\cdot\boldsymbol{E}_1\,\mathrm{d}V.
$$

这是同频复振幅的双线性关系，积分中没有复共轭。

### 电流一阶矩的多极展开

以源 $1$ 的中心作局域坐标原点，$\boldsymbol{r}$ 为相对于此原点的位矢。令 $\rho$ 为与局域电流 $\boldsymbol{j}$ 满足连续性方程的电荷密度。由分部积分，局域源的电偶极矩 $\boldsymbol{p}=\int\rho\boldsymbol{r}\,\mathrm{d}V$ 满足 $\int\boldsymbol{j}\,\mathrm{d}V=\dot{\boldsymbol{p}}=-\mathrm{i}\omega\boldsymbol{p}$。所以当电偶极矩为零时，展开 $\boldsymbol{E}_2$ 得到的常数场项消失，保留一阶项有

$$
\int \boldsymbol{j}_1\cdot\boldsymbol{E}_2\,\mathrm{d}V
\simeq (\partial_k E_{2i})(1)\,T_{ki}^{(1)},\qquad
T_{ki}^{(1)}=\int x_kj_{1i}\,\mathrm{d}V.
$$

这里 $(1)$ 表示在源 $1$ 的中心取值，重复的笛卡尔指标求和。电场在源区尺度内应可作泰勒展开。

对任一源，定义无迹电四极矩与磁偶极矩

$$
D_{ik}=\int\rho(3x_ix_k-r^2\delta_{ik})\,\mathrm{d}V,\qquad
\boldsymbol{\mathcal M}=\frac{1}{2c}\int\boldsymbol{r}\times\boldsymbol{j}\,\mathrm{d}V.
$$

由 $\dot\rho=-\nabla\cdot\boldsymbol{j}$ 对 $\dot D_{ik}$ 分部积分，得到

$$
\dot D_{ik}
=3(T_{ki}+T_{ik})-2\delta_{ik}T_{\ell\ell}
=-\mathrm{i}\omega D_{ik}.
$$

所以 $T_{ki}$ 的对称部分与电场梯度的收缩为

$$
(\partial_k E_i)\frac{T_{ki}+T_{ik}}{2}
=\frac{1}{12}(\partial_kE_i+\partial_iE_k)\dot D_{ik}
+\frac{1}{3}T_{\ell\ell}\nabla\cdot\boldsymbol{E}.
$$

在每个源附近，若 $\varepsilon$ 是非零常量标量，对方源激发的场在此处满足 $\nabla\cdot(\varepsilon\boldsymbol{E})=0$，故散度项消失。对于反对称部分，令 $\epsilon_{\ell ki}$ 为列维–奇维塔符号，由磁矩定义可写成 $(T_{ki}-T_{ik})/2=c\,\epsilon_{\ell ki}\mathcal M_\ell$，于是

$$
(\partial_k E_i)\frac{T_{ki}-T_{ik}}{2}
=c\,(\nabla\times\boldsymbol{E})\cdot\boldsymbol{\mathcal M}
=\mathrm{i}\omega\,\boldsymbol{B}\cdot\boldsymbol{\mathcal M}.
$$

因此，记 $G_{a,ik}(b)=(\partial_k E_{ai}+\partial_i E_{ak})(b)$，源 $1$ 的反应积分在这一阶为

$$
\int \boldsymbol{j}_1\cdot\boldsymbol{E}_2\,\mathrm{d}V
\simeq -\frac{\mathrm{i}\omega}{12}G_{2,ik}(1)D_{ik}^{(1)}
+\mathrm{i}\omega\,\boldsymbol{B}_2(1)\cdot\boldsymbol{\mathcal M}_1.
$$

### 电四极子与磁偶极子的倒易关系

若两个源均为纯电四极子，在保留的多极阶次只取四极矩项。将上式和交换 $1$、$2$ 后的式子代入倒易积分，约去共同因子 $-\mathrm{i}\omega/12$，得到

$$
\boxed{
(\partial_k E_{2i}+\partial_i E_{2k})(1)\,D_{ik}^{(1)}
=(\partial_k E_{1i}+\partial_i E_{1k})(2)\,D_{ik}^{(2)}.
}
$$

若两个源均为纯磁偶极子，反应积分在这一阶只取磁矩项，约去共同因子 $\mathrm{i}\omega$，得到

$$
\boxed{
\boldsymbol{B}_2(1)\cdot\boldsymbol{\mathcal M}_1
=\boldsymbol{B}_1(2)\cdot\boldsymbol{\mathcal M}_2.
}
$$

若源 $1$ 是纯电四极子而源 $2$ 是纯磁偶极子，同一个反应积分也给出二者之间的关系

$$
-\frac{1}{12}G_{2,ik}(1)D_{ik}^{(1)}
=\boldsymbol{B}_1(2)\cdot\boldsymbol{\mathcal M}_2.
$$

这里的相对负号来自 $\dot D_{ik}=-\mathrm{i}\omega D_{ik}$ 和 $\nabla\times\boldsymbol{E}=\mathrm{i}\omega\boldsymbol{B}/c$ 在所选时间约定下的符号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If $\int \mathbf{j}_{\mathrm{ex}}\mathrm{d}V = 0$ , the next terms in the expansion must be taken in the integrals (89.2):

$$
\begin{array}{l} \int \mathbf {j} _ {1} \cdot \mathbb {E} _ {2} d V _ {1} \cong \frac {\partial E _ {2 i}}{\partial x _ {k}} \int x _ {k} j _ {1 i} d V _ {1} \\ = \frac {1}{4} \left(\frac {\partial E _ {2 i}}{\partial x _ {k}} + \frac {\partial E _ {2 k}}{\partial x _ {i}}\right) \int (x _ {k} j _ {1 i} + x _ {i} j _ {1 k}) d V _ {1} \\ + \frac {1}{4} \left(\frac {\partial E _ {2 i}}{\partial x _ {k}} - \frac {\partial E _ {2 k}}{\partial x _ {i}}\right) \int (x _ {k} j _ {1 i} - x _ {i} j _ {1 k}) d V _ {1}; \end{array}
$$

we omit the suffix ex for brevity. The quadrupole moment tensor and the magnetic moment tensor are defined by

$$
\dot {D} _ {i k} = - i \omega D _ {i k} = \int [ 3 (x _ {i} j _ {k} + x _ {k} j _ {i}) - 2 \delta_ {i k} \mathbf {r} \cdot \mathbf {j} ] d V.
$$

$$
\mathcal {M} = \frac {1}{2 c} \int \mathrm{r} \times \mathrm{j} \mathrm{d} V.
$$

Using the equation $\operatorname{curl} \mathbf{E} = i\omega \mathbf{B}/c$ and assuming that $\varepsilon = \text{constant near the sources (and so div } \mathbf{E} = 0)$ , we obtain

$$
\int \mathbf {j} _ {1} \cdot \mathbf {E} _ {2} \mathrm{d} V = - \frac {i \omega}{1 2} \left(\frac {\partial E _ {2 i}}{\partial x _ {k}} + \frac {\partial E _ {2 k}}{\partial x _ {i}}\right) D _ {1, i k} + i \omega \mathbf {B} _ {2} (1) \cdot \mathcal {M} _ {1}.
$$

Hence we see that for quadrupole emitters the reciprocity theorem is

$$
\left(\frac {\partial E _ {2 i} (1)}{\partial x _ {k}} + \frac {\partial E _ {2 k} (1)}{\partial x _ {i}}\right) D _ {1, i k} = \left(\frac {\partial E _ {1 i} (2)}{\partial x _ {k}} + \frac {\partial E _ {1 k} (2)}{\partial x _ {i}}\right) D _ {2, i k},
$$

and for magnetic dipole emitters

$$
\mathbf {B} _ {2} (1) \cdot \mathcal {M} _ {1} = \mathbf {B} _ {1} (2) \cdot \mathcal {M} _ {2}.
$$

---
