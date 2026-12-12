## 题面

> [中文第 1 卷 · §21 · 第 2 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex) / [英文第 1 卷 · §21 · 第 2 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex)

两个双原子分子由同种元素的不同同位素组成。两分子的原子质量分别为 $m_1,m_2$ 和 $m_1',m_2'$。试求它们的振动角频率 $\omega$ 与 $\omega'$ 之比。

## 解答

### 解题思路

分子的振动改变的是两原子之间的距离。把动能写成质心运动与相对运动两部分，就能找出伸缩振动所对应的惯性系数。

### 相对运动与频率比

设 $q$ 为两原子间距相对平衡值的变化。沿分子轴取坐标，分子质心静止时，两原子的速度满足

$$
m_1v_1+m_2v_2=0,\qquad v_2-v_1=\dot q.
$$

解得 $v_1=-m_2\dot q/(m_1+m_2)$、$v_2=m_1\dot q/(m_1+m_2)$，代入动能得

$$
T=\frac12\mu\dot q^2,\qquad \mu=\frac{m_1m_2}{m_1+m_2}.
$$

小振幅下，相互作用势在平衡间距附近为 $U=U_0+kq^2/2+\cdots$。按题意，同位素替换只改变原子质量，两分子的相互作用势相同，因此二阶系数同为 $k$。由 $\mu\ddot q+kq=0$ 可知 $\omega=\sqrt{k/\mu}$。对第二个分子，$\omega'=\sqrt{k/\mu'}$，故

$$
\boxed{
\frac{\omega'}{\omega}
=\sqrt{\frac{\mu}{\mu'}}
=\sqrt{\frac{m_1m_2(m_1'+m_2')}
{m_1'm_2'(m_1+m_2)}}.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the atoms of the isotopes interact in the same way, we have $k = k'$ . The coefficients $m$ in the kinetic energies of the molecules are their reduced masses. According to (21.6) we therefore have

$$
\frac {\omega^ {\prime}}{\omega} = \sqrt {\frac {m _ {1} m _ {2} (m _ {1} ^ {\prime} + m _ {2} ^ {\prime})}{m _ {1} ^ {\prime} m _ {2} ^ {\prime} (m _ {1} + m _ {2})}}.
$$

[Source: Mechanics, §21, Problem 2, English PDF p. 87.]

---
