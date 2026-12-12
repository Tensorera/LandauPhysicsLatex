## 题面

> [中文第 2 卷 · §110 · 第 4 题 · 原书 PDF 第 410 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch13-ex-s110-problems.tex)

两个物体在相互引力作用下沿椭圆轨道运动。求该系统因辐射引力波而在单位时间内平均损失的角动量。采用牛顿椭圆轨道计算首阶四极辐射，并对一个轨道周期取平均。

## 解答

### 解题思路

把四极矩的二阶和三阶时间导数写在随相对位置转动的径向、切向基底中。角动量通量的反对称缩并只需计算轨道法向分量，再用面积定律对椭圆轨道求时间平均。

### 瞬时角动量通量

记 $m=m_1+m_2$、$\mu=m_1m_2/m$、$K=km$。令 $\boldsymbol n=\boldsymbol r/r$、$\boldsymbol\lambda$ 为沿真近点角增大方向的切向单位矢量，取 $\boldsymbol e_z=\boldsymbol n\times\boldsymbol\lambda$，并令 $s=\dot r$、$w=r\dot\psi$。用 $Q_{ij}=\mu(r_i r_j-r^2\delta_{ij}/3)$ 表示无迹四极矩，则从系统向外的平均角动量通量是
$$
-\overline{\dot M_\alpha}
=\frac{2k}{5c^5}\epsilon_{\alpha\beta\gamma}
\overline{\ddot Q_{\beta\delta}\dddot Q_{\gamma\delta}}.
$$
轨道及加速度都在平面内，所以通量只有 $z$ 分量。计算这个分量时，可以在二阶、三阶导数中省去与单位张量成正比的部分，因为它们缩并后是对称张量，与 $\epsilon_{z\beta\gamma}$ 缩并为零。

由 $\ddot{\boldsymbol r}=-K\boldsymbol n/r^2$ 和 $\dddot{\boldsymbol r}=K(2s\boldsymbol n-w\boldsymbol\lambda)/r^3$，先对 $Q$ 求导，再投影到径向、切向基底，得到两个平面块
$$
A=2\mu\begin{pmatrix}s^2-K/r&sw\\sw&w^2\end{pmatrix},\qquad
B=\frac{\mu K}{r^2}\begin{pmatrix}-2s&-4w\\-4w&0\end{pmatrix}.
$$
这里 $A$ 来自 $\ddot Q$，$B$ 来自 $\dddot Q$。所需反对称组合是
$$
\begin{aligned}
\epsilon_{z\beta\gamma}A_{\beta\delta}B_{\gamma\delta}
&=(A_{nn}-A_{\lambda\lambda})B_{n\lambda}
+A_{n\lambda}(B_{\lambda\lambda}-B_{nn})\\
&=\frac{4\mu^2K}{r^2}w\left(\frac{2K}{r}+2w^2-s^2\right).
\end{aligned}
$$
故待平均的向外通量为
$$
\mathcal F_z=\frac{8k\mu^2K}{5c^5r^2}w
\left(\frac{2K}{r}+2w^2-s^2\right).
$$

### 椭圆轨道的时间平均

设 $a$ 为半长轴，$e$ 为偏心率，$p=a(1-e^2)$，$q=1+e\cos\psi$。牛顿轨道给出
$$
r=\frac p q,\qquad
w=\sqrt{\frac Kp}\,q,\qquad
s=\sqrt{\frac Kp}\,e\sin\psi,\qquad
\frac{\mathrm dt}{T}=\frac{(1-e^2)^{3/2}}{2\pi q^2}\,\mathrm d\psi.
$$
代入 $\mathcal F_z$ 后，
$$
-\overline{\dot M_z}
=\frac{8k\mu^2K^{5/2}}{5c^5p^{7/2}}(1-e^2)^{3/2}
\left\langle 2q^2+2q^3-e^2q\sin^2\psi\right\rangle_\psi,
$$
其中 $\langle\ \rangle_\psi$ 是真近点角的均匀平均。三项所需的平均值分别是 $\langle q^2\rangle_\psi=1+e^2/2$、$\langle q^3\rangle_\psi=1+3e^2/2$ 和 $\langle q\sin^2\psi\rangle_\psi=1/2$，故括号平均为 $4+7e^2/2$。最终
$$
\boxed{
-\overline{\dot M_z}
=\frac{32 k^{7/2}m_1^2m_2^2\sqrt{m_1+m_2}}
{5c^5a^{7/2}(1-e^2)^2}
\left(1+\frac78e^2\right).
}
$$
角动量的平均损失方向沿轨道角动量方向。当 $e=0$ 时，以 $\omega=\sqrt{K/a^3}$ 乘上这个损失速率，正好得到圆轨道的辐射功率，即 $\overline{\dot{\mathcal E}}=\omega\,\overline{\dot M_z}$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：使用上一习题的公式（3）进行计算，类似于习题2中的推导，可得到结果：

$$
- \frac {\overline {{\mathrm{d} M _ {z}}}}{\mathrm{d} t} = \frac {3 2 k ^ {7 / 2} m _ {1} ^ {2} m _ {2} ^ {2} \sqrt {m _ {1} + m _ {2}}}{5 c ^ {5} a ^ {7 / 2}} \frac {1}{(1 - e ^ {2}) ^ {2}} \left(1 + \frac {7}{8} e ^ {2}\right).
$$

对于圆周运动 $(e = 0)$ , $\dot{\mathcal{E}}$ 和 $\dot{M}$ 的值由 $\dot{\mathcal{E}} = \dot{M}\omega$ 联系, 这也是它们之间应有的关系式.

---
