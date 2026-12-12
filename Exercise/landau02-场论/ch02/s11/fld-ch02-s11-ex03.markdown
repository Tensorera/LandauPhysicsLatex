## 题面

> [中文第 2 卷 · §11 · 第 3 题 · 原书 PDF 第 50 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex) / [英文第 2 卷 · §11 · 第 3 题 · 原书 PDF 第 44 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex)

沿用第 1 题的两体衰变。母粒子在实验室系（$L$ 系）中以速率 $V$ 运动，并衰变为两个全同粒子。它们在母粒子静止系（$C$ 系）中以相同速率 $v_0$ 沿相反方向飞出。求两粒子在 $L$ 系中的分离角 $\Theta$ 的取值范围。取 $c=1$。

## 解答

### 解题思路

两粒子的横向动量保持相反，可以把分离角写成两个出射极角之和。把 $\cot\Theta$ 写成 $s=\sin\theta_0$ 的函数，在 $0<s\le 1$ 上求极值，再单独判断沿轴发射时两个动量的方向。

### 把分离角写成一个变量的函数

先设 $0<V<1$、$v_0>0$。取 $x$ 轴沿母粒子的运动方向，令 $\theta_0$ 为粒子 1 在 $C$ 系中的极角，粒子 2 的极角便是 $\pi-\theta_0$。记 $s=\sin\theta_0$、$q=\sqrt{1-V^2}$。由纵向动量变换和横向动量不变，两个粒子在 $L$ 系中的出射极角满足

$$
\cot\theta_1=\frac{V+v_0\cos\theta_0}{qv_0s},
\qquad
\cot\theta_2=\frac{V-v_0\cos\theta_0}{qv_0s}.
$$

当 $s>0$ 时，两粒子的横向方向相反，且 $\cot\theta_1+\cot\theta_2=2V/(qv_0s)>0$。由 $\sin(\theta_1+\theta_2)=\sin\theta_1\sin\theta_2(\cot\theta_1+\cot\theta_2)>0$，知 $\theta_1+\theta_2<\pi$，所以 $\Theta=\theta_1+\theta_2$。利用余切加法公式，

$$
\cot\Theta=\frac{\cot\theta_1\cot\theta_2-1}{\cot\theta_1+\cot\theta_2}
=\frac{1}{2Vv_0q}
\left(\frac{V^2-v_0^2}{s}+V^2v_0^2s\right).
$$

$\cot\Theta$ 在 $0<\Theta<\pi$ 上严格递减，因而 $\cot\Theta$ 的最小值对应分离角的最大值。对 $s$ 求导得

$$
\frac{\mathrm{d}}{\mathrm{d}s}\cot\Theta
=\frac{1}{2Vv_0q}
\left(V^2v_0^2-\frac{V^2-v_0^2}{s^2}\right).
$$

### 极值和端点

在 $s=1$ 时，两粒子的出射极角相同，分离角为

$$
\Theta_\perp=2\arctan\!\left(\frac{v_0}{V}\sqrt{1-V^2}\right).
$$

- **$0<V<v_0$。** 导数始终为正，$\Theta$ 随 $s$ 增大而减小。沿轴发射时，两个粒子在 $L$ 系中仍方向相反，因此 $\Theta\in[\Theta_\perp,\pi]$。
- **$V=v_0$。** 对 $s>0$，$\cot\Theta$ 与 $s$ 成正比，因而 $\Theta\in[\Theta_\perp,\pi/2)$。当 $s=0$ 时，其中一个粒子在 $L$ 系中静止，分离角无定义。
- **$v_0<V<v_0/\sqrt{1-v_0^2}$。** 沿轴发射时，两粒子都朝前，故可取 $\Theta=0$。导数在 $s_*=\sqrt{V^2-v_0^2}/(Vv_0)$ 处由负变正，且 $0<s_*<1$。代入得 $\cot\Theta_{\max}=\sqrt{V^2-v_0^2}/\sqrt{1-V^2}$，所以
  $$
  0\le\Theta\le\Theta_{\max}
  =\arcsin\sqrt{\frac{1-V^2}{1-v_0^2}}<\frac{\pi}{2}.
  $$
- **$V\ge v_0/\sqrt{1-v_0^2}$，且 $v_0<V<1$。** 导数在 $0<s<1$ 上为负，最大分离角出现在 $s=1$。因此 $0\le\Theta\le\Theta_\perp<\pi/2$。等于分界速率时，$s_*=1$，两种最大角公式给出同一个值。

涉及 $v_0/\sqrt{1-v_0^2}$ 的分界只有在它小于 $1$ 时才会出现在物理速率范围内。两粒子均无质量时 $v_0=1$，任意 $0<V<1$ 都属于第一种情形。若 $V=0$ 且 $v_0>0$，分离角恒为 $\pi$。若在阈值上 $v_0=0$，有质量的两粒子随母粒子一起运动，$V>0$ 时分离角为零，$V=0$ 时两粒子均无出射方向。

原解把各区间的端点都写成严格不等式。沿轴、垂直于轴以及 $s=s_*$ 的发射均为允许构型，只要两个动量都非零，相应的极值就应计入取值范围。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In the $C$ -system, the particles fly off in opposite directions, so that $\theta_{10} = \pi - \theta_{20} \equiv \theta_0$ . According to (5.4), the connection between angles in the $C$ - and $L$ -systems is given by the formulas:

$$
\cot \theta_ {1} = \frac {v _ {0} \cos \theta_ {0} + V}{v _ {0} \sin \theta_ {0} \sqrt {1 - V ^ {2}}}, \quad \cot \theta_ {2} = \frac {- v _ {0} \cos \theta_ {0} + V}{v _ {0} \sin \theta_ {0} \sqrt {1 - V ^ {2}}}
$$

† In the classical limit, the ellipse reduces to a circle. (See Mechanics, § 16.)

(since $v_{10} = v_{20} = v_0$ in the present case). The required separation angle is $\Theta = \theta_1 + \theta_2$ , and a simple calculation gives:

$$
\cot \Theta = \frac {V ^ {2} - v _ {0} ^ {2} + V ^ {2} v _ {0} ^ {2} \sin^ {2} \theta_ {0}}{2 V v _ {0} \sqrt {1 - V ^ {2}} \sin \theta_ {0}}.
$$

An examination of the extreme for this expression gives the following ranges of possible values of $\Theta$ :

$$
\text { for } V <   v _ {0}: 2 \tan^ {- 1} \left(\frac {v _ {0}}{V} \sqrt {1 - V ^ {2}}\right) <   \Theta <   \pi ;
$$

$$
\text { for } v _ {0} <   V <   \frac {v _ {0}}{\sqrt {1 - v _ {0} ^ {2}}}: 0 <   \Theta <   \sin^ {- 1} \sqrt {\frac {1 - V ^ {2}}{1 - v _ {0} ^ {2}}} <   \frac {\pi}{2};
$$

$$
\text { for } V > \frac {v _ {0}}{\sqrt {1 - v _ {0} ^ {2}}}: 0 <   \Theta <   2 \tan^ {- 1} \left(\frac {v _ {0}}{V} \sqrt {1 - V ^ {2}}\right) <   \frac {\pi}{2}.
$$

[Source: The Classical Theory of Fields, §11, Problem 3, English PDF pp. 44–45.]

---
