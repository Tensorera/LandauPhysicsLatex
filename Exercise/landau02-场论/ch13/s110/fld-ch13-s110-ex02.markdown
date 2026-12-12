## 题面

> [中文第 2 卷 · §110 · 第 2 题 · 原书 PDF 第 409 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch13-ex-s110-problems.tex)

求两个物体在相互引力作用下沿椭圆轨道运动时，以引力波形式辐射的功率在一个轨道周期内的平均值（P. C. Peters、J. Mathews）。关于这一辐射的角分布、偏振分布和谱分布，可参阅原题脚注所列的 *Physical Review* **131**（1963），435。

## 解答

### 解题思路

四极矩辐射功率取决于四极矩的三阶时间导数。先用牛顿运动方程把这些导数写成间距、径向速度和切向速度，再用面积定律把时间平均化成真近点角积分。

### 用径向和切向速度表示瞬时功率

记 $m=m_1+m_2$、$\mu=m_1m_2/m$、$K=km$。相对轨道的半长轴为 $a$，偏心率为 $e$，半通径为 $p=a(1-e^2)$。设 $\boldsymbol n=\boldsymbol r/r$，$\boldsymbol\lambda$ 为随真近点角 $\psi$ 增大的切向单位矢量，写成
$$
\boldsymbol v=s\boldsymbol n+w\boldsymbol\lambda,\qquad
s=\dot r,\qquad w=r\dot\psi.
$$
由牛顿方程 $\ddot{\boldsymbol r}=-K\boldsymbol n/r^2$，再求一次导数，
$$
\dddot{\boldsymbol r}=\frac{K}{r^3}(2s\boldsymbol n-w\boldsymbol\lambda).
$$
用无迹四极矩 $Q_{ij}=\mu(r_i r_j-r^2\delta_{ij}/3)=D_{ij}/3$，瞬时辐射功率为 $\mathcal P=k\dddot Q_{ij}\dddot Q_{ij}/(5c^5)$。对 $r_i r_j$ 作三阶求导，得到 $r_i\dddot r_j+\dddot r_i r_j+3(\ddot r_i v_j+v_i\ddot r_j)$。代入加速度及其导数，再扣去迹，得到
$$
\dddot Q_{ij}=\frac{\mu K}{r^2}
\left[-2s\left(n_i n_j-\frac13\delta_{ij}\right)
-4w(n_i\lambda_j+\lambda_i n_j)\right].
$$
括号中两个张量相互正交，平方缩并分别为 $2/3$ 和 $2$，所以
$$
\mathcal P=\frac{8k\mu^2K^2}{15c^5r^4}(s^2+12w^2).
$$

### 对一个轨道周期积分

记 $q=1+e\cos\psi$，相对运动的单位约化质量角动量为 $\ell=\sqrt{Kp}$。轨道方程与面积定律给出
$$
r=\frac p q,\qquad
\dot\psi=\frac{\ell}{r^2},\qquad
s=\sqrt{\frac Kp}\,e\sin\psi,\qquad
w=\sqrt{\frac Kp}\,q.
$$
其中 $s$ 由 $\dot r=(\mathrm dr/\mathrm d\psi)\dot\psi$ 得出。代入功率式，
$$
\mathcal P=\frac{8k\mu^2K^3}{15c^5p^5}\,
q^4\bigl[12q^2+e^2\sin^2\psi\bigr].
$$
用 $T=2\pi a^{3/2}/\sqrt K$ 及 $\mathrm dt=r^2\mathrm d\psi/\ell$，有
$$
\frac{\mathrm dt}{T}=\frac{(1-e^2)^{3/2}}{2\pi q^2}\,\mathrm d\psi.
$$
用 $\langle\ \rangle_\psi$ 表示真近点角在 $0$ 到 $2\pi$ 上的均匀平均。余弦的奇次幂平均为零，$\langle\cos^2\psi\rangle_\psi=1/2$、$\langle\cos^4\psi\rangle_\psi=3/8$、$\langle\cos^2\psi\sin^2\psi\rangle_\psi=1/8$，故
$$
\begin{aligned}
\big\langle12q^4+e^2 q^2\sin^2\psi\big\rangle_\psi
&=12\left(1+3e^2+\frac38e^4\right)
+\frac12e^2+\frac18e^4\\
&=12+\frac{73}{2}e^2+\frac{37}{8}e^4.
\end{aligned}
$$
因此
$$
\boxed{
\overline{\mathcal P}=-\overline{\dot{\mathcal E}}
=\frac{32 k^4m_1^2m_2^2(m_1+m_2)}{5c^5a^5}
\frac{1+\frac{73}{24}e^2+\frac{37}{96}e^4}{(1-e^2)^{7/2}}.
}
$$
每周期辐射的能量为 $T\overline{\mathcal P}$。当 $e=0$ 时，$a=r$，结果化为圆轨道的功率。固定半长轴时，增大偏心率会增大平均功率，此结论适用于近心点仍满足弱场、低速条件的轨道。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：区别于圆周运动情况，距离 $r$ 和角速度沿着轨道按下面的规律变化：

$$
\frac {a (1 - e ^ {2})}{r} = 1 + e \cos \psi , \quad \frac {\mathrm{d} \psi}{\mathrm{d} t} = \frac {1}{r ^ {2}} [ k (m _ {1} + m _ {2}) a (1 - e ^ {2}) ] ^ {1 / 2},
$$

其中 $e$ 是偏心率，而 $a$ 是轨道的半长轴（参考本教程第一卷 §15）。使用 (110.16) 进行相当长的运算得到

$$
- \frac {\mathrm{d} \mathcal {E}}{\mathrm{d} t} = \frac {8 k ^ {4} m _ {1} ^ {2} m _ {2} ^ {2} (m _ {1} + m _ {2})}{1 5 a ^ {5} c ^ {5} (1 - e ^ {2}) ^ {5}} (1 + e \cos \psi) ^ {4} [ 1 2 (1 + e \cos \psi) ^ {2} + e ^ {2} \sin^ {2} \psi ].
$$

对一个转动周期求平均时使用对 $\mathrm{d}\psi$ 的积分替换对 $\mathrm{dt}$ 的积分，导出如下结果：

$$
- \frac {\overline {{\mathrm{d} \mathcal {E}}}}{\mathrm{d} t} = \frac {3 2 k ^ {4} m _ {1} ^ {2} m _ {2} ^ {2} (m _ {1} + m _ {2})}{5 c ^ {5} a ^ {5}} \frac {1}{(1 - e ^ {2}) ^ {7 / 2}} \left(1 + \frac {7 3}{2 4} e ^ {2} + \frac {3 7}{9 6} e ^ {4}\right).
$$

我们注意到辐射强度随着轨道偏心率的增加而快速增长.

原书脚注

① 关于这个辐射的角分布，偏振分布和谱分布可参考 Phys. Rev. 1963. V. 131. P. 435.

---
