## 题面

> [中文第 7 卷 · §21 · 第 5 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 5 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根长为 $l$ 的圆截面杆，两端固支，并被施加扭转。求使直杆形状失去稳定性的临界扭转。

## 解答

### 解题思路

已有扭矩沿杆的局部切线作用，杆轴稍有弯曲时，这个扭矩就会耦合两个横向位移分量。把两个分量合成一个复函数，再由两端的位移和转角条件求允许的最小扭转。

### 扭转直杆的线性弯曲方程

设 $\boldsymbol t$ 为杆轴的单位切向量，$s$ 为弧长，$EI$ 为弯曲刚度，$C$ 为扭转刚度，$\tau$ 为单位长度扭转角。直杆的轴向扭矩记为 $H=C\tau$，端到端的相对扭转角为 $\tau l$。取直杆无初始轴向拉力或压力。杆身无分布力与分布力偶，截面内力 $\boldsymbol F$ 和内力矩 $\boldsymbol M$ 满足

$$
\frac{\mathrm d\boldsymbol F}{\mathrm ds}=0,\qquad
\frac{\mathrm d\boldsymbol M}{\mathrm ds}
+\boldsymbol t\times\boldsymbol F=0,\qquad
\boldsymbol M=EI\,\boldsymbol t\times\frac{\mathrm d\boldsymbol t}{\mathrm ds}
+H\boldsymbol t .
$$

力矩平衡沿 $\boldsymbol t$ 的分量给出 $H$ 沿杆长为常数。代入力矩表达式，再对平衡式求一次导数，以消去未知的常截面力。在线性近似中，可取 $s\simeq z$、$\boldsymbol t\simeq\boldsymbol e_z+(X',Y',0)$。由于直杆基态的 $\boldsymbol F$ 为零，求导得到的 $\boldsymbol t'\times\boldsymbol F$ 是二阶项。于是

$$
EI\,\boldsymbol e_z\times\boldsymbol t'''+H\boldsymbol t''=0.
$$

记 $\kappa=H/(EI)$，两横向分量满足

$$
Y^{(4)}-\kappa X''=0,\qquad
X^{(4)}+\kappa Y''=0.
$$

令 $\xi=X+iY$，则

$$
\boxed{\xi^{(4)}-i\kappa\xi''=0.}
$$

这里内力矩方程求导后出现的是切向量的三阶导数。切向量已经含有位移的一阶导数，所以位移方程是四阶的，中文材料的三阶位移式少写了一撇。

### 固支约束与临界扭转

两固支端的横向位移和斜率均为零。对 $\kappa\ne0$，通解由 $1,z,z^2,e^{i\kappa z}$ 四项组成。施加 $\xi(0)=\xi'(0)=0$ 后，可写为

$$
\xi=A(1+i\kappa z-e^{i\kappa z})+Bz^2.
$$

令 $q=\kappa l$。右端的两个条件为

$$
A(1+iq-e^{iq})+Bl^2=0,\qquad
Aiq(1-e^{iq})+2Bl^2=0.
$$

消去 $B$，非零解要求

$$
(2-iq)e^{iq}=2+iq,
\qquad
\tan\frac q2=\frac q2.
$$

当 $\kappa=0$ 时，直接解 $\xi^{(4)}=0$ 并施加四个固支条件，只得零解。对于 $q>0$，令 $v=q/2$。在 $0<v<\pi/2$ 有 $\tan v>v$，在 $\pi/2<v<\pi$ 有 $\tan v<0$。首个正根在 $(\pi,3\pi/2)$ 内，为 $v\simeq4.493409$。反转扭矩相当于对位移方程取复共轭，因此两种扭转方向的临界大小相同。

$$
\boxed{
|\tau|_{\mathrm c}\simeq\frac{8.9868\,EI}{Cl},
\qquad
|\tau l|_{\mathrm c}\simeq\frac{8.9868\,EI}{C},
\qquad
|H|_{\mathrm c}\simeq\frac{8.9868\,EI}{l}.
}
$$

在固支条件下，线性弯曲刚度对应的二次型为 $\tfrac12\int_0^l[EI(X''^2+Y''^2)-H(X'Y''-Y'X'')]\,\mathrm dz$。零扭矩时它为正定，首个非零模态使它出现零值。把该模态代入同方向且更大的扭矩，二次型变为负值，直杆因而失去稳定性。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The critical value of the torsion angle is determined by the appearance of non-zero solutions of the equations for slight bending of a twisted rod. To derive these equations, we substitute the expression (19.7) $M = EI t \times dt/dl + C \tau t$ , where $\tau$ is the constant torsion angle, in equation (19.3). This gives

$$
E I \mathbf {t} \times \frac {\mathrm{d} ^ {2} \mathbf {t}}{\mathrm{d} l ^ {2}} + C \tau \frac {\mathrm{d} \mathbf {t}}{\mathrm{d} l} - \mathbf {F} \times \mathbf {t} = 0.
$$

We differentiate; since the bending is not large, t may be regarded as a constant vector $t_{0}$ along the axis of the rod (the z-axis) in differentiating the first and third terms. Since also dF/dl = 0 (there being no external forces except at the ends of the rod), we obtain

$$
E I \mathbf {t} _ {0} \times \frac {\mathrm{d} ^ {3} \mathbf {t}}{\mathrm{d} l ^ {3}} + C \tau \frac {\mathrm{d} ^ {2} \mathbf {t}}{\mathrm{d} l ^ {2}} = 0,
$$

or, in components,

$$
Y ^ {(\mathrm{iv})} - \kappa X ^ {\prime \prime \prime} = 0,
$$

$$
X ^ {(\mathrm{iv})} + \kappa Y ^ {\prime \prime \prime} = 0,
$$

where $\kappa = C\tau /EI$ . Taking as the unknown function $\xi = X + iY$ , we obtain $\xi^{(1\nu)} - i\kappa \xi^{\prime \prime \prime} = 0$ . We seek a solution which satisfies the conditions $\xi = 0$ , $\xi^{\prime} = 0$ for $z = 0$ and $z = l$ , in the form $\xi = a(1 + i\kappa z - e^{ikz}) + bz^2$ , and obtain as the compatibility condition of the equations for $a$ and $b$ the relation $e^{ikl} = (2 + i\kappa l) / (2 - i\kappa l)$ , whence $\frac{1}{2}\kappa l = \tan \frac{1}{2}\kappa l$ . The smallest root of this equation is $\frac{1}{2}\kappa l = 4\cdot 49$ , so that $\tau_{\mathrm{cr}} = 8\cdot 98EI / Cl$ .

---
