## 题面

> [中文第 4 卷 · §92 · 第 5 题 · 原书 PDF 第 412 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex) / [英文第 4 卷 · §92 · 第 5 题 · 原书 PDF 第 413 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex)

求一个慢电子被一个原子散射时发出的轫致辐射能量。设原子的特征尺寸为 $a$，电子的入射动量大小为 $p$，取低能极限 $pa/\hbar\ll1$。

## 解答

### 解题思路

先利用低能弹性散射的各向同性，把初、末散射态都写成平面波与球面波之和。求出动量矩阵元后，将发射截面按光子能量加权积分，就能得到一个原子对入射电子束的辐射能量损失。

### 低能散射态的动量矩阵元

先取 $\hbar=c=1$，并忽略原子反冲。设电子质量为 $m$，初、末动量为 $\mathbf p,\mathbf p'$，对应速度为 $\mathbf v=\mathbf p/m,\mathbf v'=\mathbf p'/m$。入射动能为 $\varepsilon=p^2/(2m)$，发射光子后有

$$
\omega=\frac{p^2-p'^2}{2m}.
$$

在通常的低能极限，$s$ 波占主导，散射振幅可取为实常数 $f$，弹性微分截面为 $\mathrm d\sigma_{\mathrm{el}}=f^2\mathrm d\Omega_{p'}$。这里采用非共振的阈值近似，若散射长度异常大，还须满足 $p|f|\ll1$ 才能把振幅视为常数。对主要贡献来自的原子外部区域 $r\gg a$，取单位入射平面波振幅，初态和用于末态投影的散射态分别为

$$
\psi_i^{(+)}=e^{i\mathbf p\cdot\mathbf r}+f\frac{e^{ipr}}{r},
\qquad
\psi_f^{(-)}=e^{i\mathbf p'\cdot\mathbf r}+f\frac{e^{-ip'r}}{r}.
$$

偶极辐射所需的矩阵元为 $\mathbf p_{fi}=\langle\psi_f^{(-)}|-i\nabla|\psi_i^{(+)}\rangle$。平面波之间的项正比于 $\delta^{(3)}(\mathbf p-\mathbf p')$，对 $\omega>0$ 无贡献。两个球面波之间的项含有一个径向单位矢量，角积分为零。余下两个交叉项可用同一个积分计算

$$
\lim_{\eta\to0^+}
\int \mathrm d^3r\,
e^{-i\mathbf q\cdot\mathbf r}\frac{e^{ikr-\eta r}}{r}
=\frac{4\pi}{q^2-(k+i0)^2}.
$$

这个积分先对方向积分，再计算径向积分 $\frac{4\pi}{q}\int_0^\infty e^{ikr-\eta r}\sin(qr)\,\mathrm dr$ 即得。末态球面波与初态平面波相乘时，动量算符给出 $\mathbf p$。另一个交叉项可分部积分，把动量算符移到末态平面波上，得到 $\mathbf p'$。所以在低能近似下

$$
\mathbf p_{fi}
=4\pi f\left(\frac{\mathbf p}{p^2-p'^2}
+\frac{\mathbf p'}{p'^2-p^2}\right)
=\frac{2\pi f}{\omega}(\mathbf v-\mathbf v').
$$

把外部波函数延拓到 $r=0$ 是求领先项的做法。上式中的分母来自长距离积分，原子内部有限区域的积分没有这一增强。

### 从发射截面到辐射能量

对光子的两个横向偏振求和并积分光子方向，得到角因子 $8\pi/3$。光子相空间与电磁耦合合起来给出 $\frac{4\alpha}{3}\omega\,\mathrm d\omega\,|\mathbf p_{fi}/m|^2$。再用能量守恒积分末电子的径向相空间，得到 $mp'\,\mathrm d\Omega_{p'}/(2\pi)^3$，并除以入射通量 $v$。代入矩阵元并恢复通常单位，有

$$
\mathrm d\sigma_{\omega p'}
=\frac{2\alpha}{3\pi c^2}\frac{p'}p
|\mathbf v-\mathbf v'|^2\,
\mathrm d\sigma_{\mathrm{el}}\frac{\mathrm d\omega}{\omega},
\qquad
\frac{p'}p=\sqrt{1-\frac{\hbar\omega}{\varepsilon}}.
$$

软光子极限下 $p'/p\to1$，辐射因子正比于碰撞中速度改变量的平方。上式对整个允许光子能区都能分离出 $\mathrm d\sigma_{\mathrm{el}}$，所用的条件是 $f$ 在相关电子能区内近似恒定。

对末电子方向积分时，由于弹性散射各向同性，$\mathbf v\cdot\mathbf v'$ 项的平均值为零。取 $\sigma_{\mathrm{el}}=4\pi f^2$，得

$$
\mathrm d\sigma_{\omega}
=\frac{2\alpha}{3\pi c^2}\frac{p'}p
(v^2+v'^2)\sigma_{\mathrm{el}}\frac{\mathrm d\omega}{\omega}.
$$

这里 $p'/p$ 是无量纲的相空间比。中文所给式 (2) 分母多出的一个 $p$ 与方向积分及截面量纲均不符。

令 $x=\hbar\omega/\varepsilon$，则 $v'^2=v^2(1-x)$，积分范围为 $0\le x\le1$。能量加权截面为

$$
\begin{aligned}
\varkappa_{\mathrm{rad}}
&=\int_0^{\varepsilon/\hbar}\hbar\omega\,\mathrm d\sigma_\omega\\
&=\frac{2\alpha}{3\pi}\sigma_{\mathrm{el}}\varepsilon
\frac{v^2}{c^2}\int_0^1\sqrt{1-x}(2-x)\,\mathrm dx\\
&=\frac{32}{45\pi}\alpha\,\sigma_{\mathrm{el}}\varepsilon
\left(\frac vc\right)^2,
\end{aligned}
$$

其中积分值为 $2/3+2/5=16/15$。$\varkappa_{\mathrm{rad}}$ 的量纲是能量乘面积。在领先辐射阶，以一次弹性散射为归一化的平均辐射能量为 $\varkappa_{\mathrm{rad}}/\sigma_{\mathrm{el}}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the condition $pa \ll 1$ (where $a$ denotes the atomic dimensions), the scattering by the atom is isotropic and does not depend on the electron energy; see QM, §132. The wave functions of the initial and final states of the electron may be written

$$
\psi_ {i} = e ^ {i \mathbf {p} \cdot \mathbf {r}} + f e ^ {i p r} / r, \quad \psi_ {f} = e ^ {i \mathbf {p} ^ {\prime} \cdot \mathbf {r}} + f e ^ {- i p ^ {\prime} r} / r,
$$

where $f$ is the constant real scattering amplitude. These expressions pertain to the asymptotic range of distances $r \gg a$ , which in the present case is the important range: $r \sim 1/p \gg a$ . The matrix element calculated from these functions is

$$
\mathbf {p} _ {f i} = (2 \pi f / \omega) (\mathbf {v} - \mathbf {v} ^ {\prime});
$$

the integrals are calculated as in Problem 3. Substituting this expression in (92.12), we obtain the cross-section for radiation with scattering of the electron in the direction $\mathbf{p}'$ , in ordinary units,

$$
d \sigma_ {\omega p ^ {\prime}} = \frac {2 \alpha p ^ {\prime}}{3 \pi p c ^ {2}} (\mathbf {v} - \mathbf {v} ^ {\prime}) ^ {2} d \sigma_ {\mathrm{el}} \frac {d \omega}{\omega},\tag{1}
$$

where $d\sigma_{\mathrm{el}} = f^2 d o_{p'}$ is the differential cross-section for elastic scattering. When $\hbar \omega \ll p^2 / 2m$ , we can take $p \approx p'$ , and this formula then becomes, as it should, the non-relativistic expression for the emission of soft photons; see §98.†

Integrating (1) over the directions of $p'$ , we obtain

$$
d \sigma_ {\omega} = \frac {2 \alpha p ^ {\prime}}{3 \pi c ^ {2} p} (v ^ {2} + v ^ {\prime 2}) \sigma_ {\mathrm{el}} \frac {d \omega}{\omega},\tag{2}
$$

where $\sigma_{el}=4\pi f^{2}$ is the total elastic scattering cross-section. Lastly, multiplying by $\hbar\omega$ and integrating with respect to $\omega$ from 0 to $p^{2}/2m=\varepsilon$ , we obtain the “effective retardation”

$$
\kappa_ {\mathrm{rad}} = \int \hbar \omega d \sigma_ {\omega} = \frac {3 2}{4 5 \pi} \alpha \sigma_ {\mathrm{el}} \varepsilon (v / c) ^ {2}.\tag{3}
$$

† The fact that “factorization” of the cross-section (the separation of the factor $\sigma_{el}$ ) occurs here for any $\omega$ is to some extent accidental, arising because the scattering amplitude is independent of the energy.

---
