## 题面

> [中文第 3 卷 · §87 · 第 2 题 · 原书 PDF 第 324 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s87-problems.tex) / [英文第 3 卷 · §87 · 第 2 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s87-problems.tex)

一双原子分子具有恒定的分子偶极矩。求它在外电场中属于洪特情形 $b$ 的谱项的斯塔克分裂，设电子轨道角动量在分子轴上的投影 $\Lambda\ne0$。

## 解答

### 解题思路

情形 $b$ 中，分子轴上的轨道投影 $\Lambda$ 与不含自旋的角动量 $\mathbf K$ 相联系，电场却以总角动量 $\mathbf J$ 的空间投影 $M_J$ 区分各态。先将分子轴方向投影到 $\mathbf K$，再将 $\mathbf K$ 投影到 $\mathbf J$，即可求出一阶位移。

### 两次角动量投影

取电场沿 $z$ 轴，写 $\mathbf d=d\mathbf n$，其中 $\mathbf n$ 为分子轴单位矢量，故微扰为 $\hat V=-d\mathcal E n_z$。角动量以 $\hbar$ 为单位，$\hat{\mathbf J}=\hat{\mathbf K}+\hat{\mathbf S}$，其中 $\hat{\mathbf S}$ 是电子总自旋。

在固定 $K$ 和有符号 $\Lambda$ 的子空间内，由旋转对称性及 $\mathbf n\cdot\hat{\mathbf K}=\Lambda$，$\mathbf n$ 的投影为
$$
\mathbf n\ \longmapsto\ \frac{\Lambda}{K(K+1)}\hat{\mathbf K}.
$$
耦合自旋后，在固定 $K,S,J$ 的子空间内，$\hat{\mathbf K}$ 的投影又与 $\hat{\mathbf J}$ 成正比。由
$$
2\hat{\mathbf K}\cdot\hat{\mathbf J}
=\hat{\mathbf J}^{\,2}+\hat{\mathbf K}^{\,2}-\hat{\mathbf S}^{\,2},
$$
得到
$$
\langle K S J M_J|\hat K_z|K S J M_J\rangle
=M_J\,\frac{J(J+1)+K(K+1)-S(S+1)}{2J(J+1)}.
$$
将两次投影相乘，即得
$$
\boxed{
\Delta E_{M_J,\Lambda}^{(1)}
=-d\mathcal E\,M_J\Lambda
\frac{J(J+1)-S(S+1)+K(K+1)}
{2K(K+1)J(J+1)}
}
\qquad(J>0).
$$
当 $J=0$ 时，矢量算符在该角动量空间内的对角元为零，因此一阶位移为零。令 $S=0$、$J=K$，上式化为 $-d\mathcal E\,M_J\Lambda/[J(J+1)]$，与无自旋时 $\Omega=\Lambda$ 的投影公式一致。

上式给出固定 $K,S,J$ 下两个有符号 $\Lambda$ 分支的线性位移。若存在可分辨的零场 $\Lambda$ 双重分裂，线性式适用于该 $M_J$ 分量的电场耦合大于双重分裂尺度、同时仍小于到其他相关能级间距的范围。在更弱的场中，具有确定宇称的两个零场分量各自从二阶开始移动。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the same method we have

$$
\Delta E = - \varepsilon d M _ {J} \Lambda \frac {J (J + 1) - S (S + 1) + K (K + 1)}{2 K (K + 1) J (J + 1)}.
$$

[Source: Quantum Mechanics, §87, Problem 2, English PDF p. 352.]

---
