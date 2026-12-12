## 题面

> [中文第 2 卷 · §110 · 第 3 题 · 原书 PDF 第 409 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch13-ex-s110-problems.tex)

由作稳态运动的物体组成的系统辐射引力波。求该系统角动量损失速率的时间平均值。

## 解答

### 解题思路

能量通量取决于波形随时间的变化，角动量通量还取决于波形在空间转动下的变化。对四极波作无穷小转动，再把远区通量对方向积分，就能得到含四极矩二阶和三阶导数的平均损失公式。

### 从远区波形求角动量通量

取系统质心为原点。定义 $Q_{ij}=\int \rho(x_i x_j-r^2\delta_{ij}/3)\,\mathrm d^3x$，并记 $D_{ij}=3Q_{ij}$。在四极近似下，距系统 $R$ 的远区横向无迹波形可写为
$$
h^{\rm TT}_{ij}=\frac{2k}{c^4R}\,\Lambda_{ij,ab}(\boldsymbol n)\ddot Q_{ab}(t-R/c),
$$
其中 $\Lambda$ 把对称张量投影到垂直于传播方向 $\boldsymbol n$ 的横向无迹部分。

取 $\epsilon_{123}=1$，以 $\delta_\alpha$ 表示绕正 $x^\alpha$ 轴的单位角度主动转动。出射波的角动量通量由转动的诺特流给出，其远区球面积分为
$$
\mathcal F_\alpha=\frac{c^3R^2}{32\pi k}
\int\overline{\dot h^{\rm TT}_{ij}(\delta_\alpha h^{\rm TT})_{ij}}\,\mathrm d\Omega .
$$
这里 $\delta_\alpha h^{\rm TT}$ 包括旋转波形的方向参数和旋转其张量指标。通量的符号可从出射条件看出，波形的径向导数为 $-\dot h^{\rm TT}/c$，而波场的径向诺特流含有负的径向导数。由于投影随方向协变，转动整个波形等价于在固定观测方向上投影转动后的源四极矩。具体地，
$$
(\delta_\alpha Q)_{ij}=\epsilon_{i\alpha b}Q_{bj}+\epsilon_{j\alpha b}Q_{ib},
\qquad
\delta_\alpha h^{\rm TT}
=\frac{2k}{c^4R}\Lambda(\boldsymbol n)\delta_\alpha\ddot Q.
$$

对任意对称无迹张量 $X,Y$，角积分满足
$$
\int(\Lambda X)_{ij}(\Lambda Y)_{ij}\,\mathrm d\Omega
=\frac{8\pi}{5}X_{ij}Y_{ij}.
$$
这是因为方向积分后的算符在五维对称无迹张量空间上必须是恒等算符的倍数。每一方向上的 $\Lambda$ 是秩为二的正交投影，所以积分算符的迹为 $8\pi$，恒等算符的系数为 $8\pi/5$。代入通量式，并利用四极矩的对称性合并转动的两项，
$$
\mathcal F_\alpha
=\frac{k}{5c^5}\,\overline{\dddot Q_{ij}(\delta_\alpha\ddot Q)_{ij}}
=\frac{2k}{5c^5}\epsilon_{\alpha\beta\gamma}
\overline{\ddot Q_{\beta\delta}\dddot Q_{\gamma\delta}}.
$$
稳态或周期运动的时间平均消去近区场储存的角动量的全导数，源的平均变化率等于向外通量的负值。因此
$$
\boxed{
\overline{\dot M_\alpha}
=-\frac{2k}{45c^5}\epsilon_{\alpha\beta\gamma}
\overline{\ddot D_{\beta\delta}\dddot D_{\gamma\delta}}.
}
$$

### 时间导数与符号核对

时间平均下两次分部积分给出
$$
\overline{D_{\beta\delta}D^{(5)}_{\gamma\delta}}
=\overline{\ddot D_{\beta\delta}\dddot D_{\gamma\delta}}.
$$
这说明采用辐射反作用力求力矩时，五阶导数应落在与力的指标 $\gamma$ 缩并的四极矩上。材料的末式把 $\beta,\gamma$ 上的导数次序互换了，交替符号因此使该式反号。对于绕正 $z$ 轴的圆轨道，$\epsilon_{z\beta\gamma}\ddot D_{\beta\delta}\dddot D_{\gamma\delta}>0$，所得 $\overline{\dot M_z}<0$，与波带走正的轴向角动量一致。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：为了便于书写公式，我们将物体系统临时看做是由一些离散的粒子组成的。系统能量的平均损失速率可以认为是作用在粒子上的“摩擦力”f所做的功：

$$
\frac {\overline {{\mathrm{d} \mathcal {E}}}}{\mathrm{d} t} = \sum \overline {{f \cdot v}}\tag{1}
$$

（给粒子编号的指标没有写出）. 那么角动量的平均损失速率可以这样计算：

$$
\frac {\overline {{\mathrm{d} M _ {\alpha}}}}{\mathrm{d} t} = \sum \overline {{(\boldsymbol {r} \times \boldsymbol {f}) _ {\alpha}}} = \sum e _ {\alpha \beta \gamma} \overline {{x _ {\beta} f _ {\gamma}}}\tag{2}
$$

(与公式 (75.7) 的推导进行比较). 为了确定 $f$ 我们写出

$$
\frac {\overline {{\mathrm{d} \mathcal {E}}}}{\mathrm{d} t} = - \frac {k}{4 5 c ^ {5}} \overline {{\stackrel {\cdots} {D _ {\alpha \beta}} \stackrel {\cdots} {D _ {\alpha \beta}}}} = - \frac {k}{4 5 c ^ {5}} \overline {{\dot {D} _ {\alpha \beta} D _ {\alpha \beta} ^ {(\mathrm{V})}}}
$$

（使用了对时间的全导数的平均值等于零这个等式）. 将 $\dot{D}_{\alpha \beta} = \sum m(3x_{\alpha}v_{\beta} + 3x_{\beta}v_{\alpha} - 2r \cdot v\delta_{\alpha \beta})$ 代入此式并且和（1）进行比较，我们得到

$$
f _ {\alpha} = - \frac {2 k}{1 5 c ^ {5}} D _ {\alpha \beta} ^ {(\pmb {v})} m x _ {\beta}.
$$

将上式代入（2）可导出结果：

$$
\overline {{\frac {\mathrm{d} M _ {\alpha}}{\mathrm{d} t}}} = - \frac {2 k}{4 5 c ^ {5}} e _ {\alpha \beta \gamma} \overline {{D _ {\beta \delta} ^ {(v)} D _ {\gamma \delta}}} = - \frac {2 k}{4 5 c ^ {5}} e _ {\alpha \beta \gamma} \overline {{\dddot {D} _ {\beta \delta} \ddot {D} _ {\gamma \delta}}}.\tag{3}
$$

---
