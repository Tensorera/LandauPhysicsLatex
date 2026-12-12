## 题面

> [中文第 2 卷 · §78 · 第 2 题 · 原书 PDF 第 256 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 2 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

一束线偏振平面波被一个在弹性回复力作用下作小振动的电荷散射。求散射的有效截面。设入射波的角频率为 $\omega$，振子的固有角频率为 $\omega_0$，采用高斯单位制和经典电偶极近似。

## 解答

### 解题思路

先求入射电场驱动的稳态振动，再对位移求两次时间导数，因为散射功率由电偶极矩的二阶导数决定。弹性回复力改变了振幅，辐射的角分布仍由振动轴在观察方向垂面上的投影给出。

### 求受迫振动和散射截面

设振子的质量为 $m$、电荷为 $e$，平衡位置处的入射电场为 $\boldsymbol E_0\cos(\omega t+\alpha)$。在小振幅近似下，位移 $\boldsymbol r$ 满足

$$
\ddot{\boldsymbol r}+\omega_0^2\boldsymbol r
=\frac{e}{m}\boldsymbol E_0\cos(\omega t+\alpha).
$$

保留由入射波驱动的频率为 $\omega$ 的分量。把与电场同频的余弦代入方程，在 $\omega\ne\omega_0$ 时得到

$$
\boldsymbol r(t)=
\frac{e\boldsymbol E_0}{m(\omega_0^2-\omega^2)}
\cos(\omega t+\alpha),\qquad
\ddot{\boldsymbol d}(t)
=-\frac{e^2\omega^2\boldsymbol E_0}{m(\omega_0^2-\omega^2)}
\cos(\omega t+\alpha),
$$

其中 $\boldsymbol d=e\boldsymbol r$ 是随时间变化的电偶极矩。令 $\theta$ 为入射电场的偏振方向与散射方向 $\boldsymbol n'$ 的夹角。用平均角功率 $\langle|\ddot{\boldsymbol d}\times\boldsymbol n'|^2\rangle/(4\pi c^3)$ 除以入射波的平均能流 $c|\boldsymbol E_0|^2/(8\pi)$，得到

$$
\boxed{
d\sigma=
\left(\frac{e^2}{mc^2}\right)^2
\frac{\omega^4}{(\omega_0^2-\omega^2)^2}\sin^2\theta\,d\Omega,
\qquad
\sigma=\frac{8\pi}{3}
\left(\frac{e^2}{mc^2}\right)^2
\frac{\omega^4}{(\omega_0^2-\omega^2)^2}.
}
$$

总截面用了 $\int\sin^2\theta\,d\Omega=8\pi/3$。当 $\omega_0=0$ 时恢复自由电荷的截面。在无阻尼模型的精确共振处，受迫振幅随时间线性增长，因而不存在有限的稳态截面；要计算共振附近的稳态结果，需在运动方程中计入阻尼。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The equation of motion of the charge in the incident field $E = E_{0} \cos(\omega t + \alpha)$ is

$$
\ddot {\mathbf {r}} + \omega_ {0} ^ {2} \mathbf {r} = \frac {e}{m} \mathbf {E} _ {0} \cos (\omega t + \alpha),
$$

where $\omega_0$ is the frequency of its free vibrations. For the forced vibrations, we then have

$$
\mathbf {r} = \frac {e \mathbf {E} _ {0} \cos (\omega t + \alpha)}{m \left(\omega_ {0} ^ {2} - \omega^ {2}\right)}.
$$

Calculating d from this, we find

$$
d \sigma = \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} \frac {\omega^ {4}}{\left(\omega_ {0} ^ {2} - \omega^ {2}\right) ^ {2}} \sin^ {2} \theta d o
$$

(θ is the angle between E and n).

[Source: The Classical Theory of Fields, §78, Problem 2, English PDF p. 230.]

---
