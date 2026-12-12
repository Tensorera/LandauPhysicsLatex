## 题面

> [中文第 3 卷 · §80 · 第 2 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s80-problems.tex) / [英文第 3 卷 · §80 · 第 2 题 · 原书 PDF 第 323 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s80-problems.tex)

求两个基态原子分别结合成 $\mathrm{HCl}$ 和 $\mathrm{CO}$ 时所能得到的全部分子电子谱项。

## 解答

### 解题思路

先耦合基态原子的自旋，并按轨道角动量的核轴投影数出 $\Sigma,\Pi,\Delta$。异核分子中，包含核轴的平面反射仍保持两核各自不动，因而可用两个原子的内禀宇称和零投影态的旋转因子判定 $\Sigma$ 的正负号。

### 求反射符号

在分离原子极限，把两个原子的轨道角动量耦合为 $L$，自旋耦合为 $S$。对轨道投影为零的分量 $|L,0\rangle$，含核轴的平面反射可分解为关于各原子中心的局域反演和绕垂直于该平面的轴旋转 $\pi$。设两原子的内禀宇称分别为 $\pi_A,\pi_B$，则

$$
\sigma_v(\Sigma)=\pi_A\pi_B(-1)^L.
$$

原子组态的宇称为 $(-1)^{\sum_i\ell_i}$，其中 $\ell_i$ 为单电子轨道角动量量子数。氢的 $1s$、碳的 $2p^2$ 和氧的 $2p^4$ 都是偶宇称，氯的 $3p^5$ 为奇宇称，此处略去的闭壳层均为偶宇称。异核分子的中心反演会互换不同的原子，故分子谱项没有 $g/u$ 标记。

### 氯化氢

氢的基态为偶宇称 ${}^2S$，氯的基态为奇宇称 ${}^2P$。轨道角动量 $0$ 与 $1$ 只能耦合成 $L=1$，核轴投影 $0$ 给一个 $\Sigma$，投影 $\pm1$ 给一个 $\Pi$。这里 $\pi_A\pi_B=-1$，故 $\Sigma$ 的反射符号为 $(-1)(-1)^1=+1$。两个自旋 $1/2$ 耦合成 $S=0,1$，所以

$$
\mathrm{HCl}:\qquad
{}^1\Sigma^+,\quad {}^1\Pi,\quad
{}^3\Sigma^+,\quad {}^3\Pi.
$$

### 一氧化碳

碳和氧的基态均为偶宇称 ${}^3P$。两个 $\ell=1$ 可耦合成 $L=0,1,2$。$L=0$ 给 $\Sigma^+$，$L=1$ 给 $\Sigma^-$ 和 $\Pi$，$L=2$ 给 $\Sigma^+$、$\Pi$ 和 $\Delta$。同时两个自旋 $1$ 可耦合成 $S=0,1,2$，每个 $S$ 都有这套轨道谱项，故

$$
\begin{aligned}
\mathrm{CO}:\qquad
&2\,{}^1\Sigma^+,\quad {}^1\Sigma^-,\quad 2\,{}^1\Pi,\quad {}^1\Delta,\\
&2\,{}^3\Sigma^+,\quad {}^3\Sigma^-,\quad 2\,{}^3\Pi,\quad {}^3\Delta,\\
&2\,{}^5\Sigma^+,\quad {}^5\Sigma^-,\quad 2\,{}^5\Pi,\quad {}^5\Delta.
\end{aligned}
$$

前置的 $2$ 表示该类谱项出现两次。两个 $\Sigma^+$ 来自 $L=0,2$，两个 $\Pi$ 来自 $L=1,2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When unlike atoms are combined, the parity of their states is important also. From formula (31.6) we find that the normal states of the H. O and C atoms are even, while that of the Cl atom is odd (see Table 3 for the electron configurations of these atoms). From the rules given above, we have

HCl molecule (atoms in the $^{2}S_{g}$ and $^{2}P_{u}$ states):

$$
{ } ^ { 1 , 3 } \Sigma ^ { + } , \quad { } ^ { 1 , 3 } \Pi ;
$$

CO molecule (both atoms in the $^{3}P_{g}$ state):

$$
2 ^ {1, 3, 5} \Sigma^ {+}, \quad 1, 3, 5 \Sigma^ {-}, \quad 2 ^ {1, 3, 5} \Pi , \quad 1, 3, 5 \Delta .
$$

[Source: Quantum Mechanics, §80, Problem 2, English PDF p. 323.]

---
