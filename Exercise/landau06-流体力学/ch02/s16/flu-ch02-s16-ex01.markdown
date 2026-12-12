## 题面

> [中文第 6 卷 · §16 · 第 1 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s16-problems.tex) / [英文第 6 卷 · §16 · 第 1 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s16-problems.tex)

对不可压缩流体的势流，把式（16.3）中表示黏性导致的动能变化率的体积分改写为流动区域边界上的面积分。

## 解答

### 解题思路

势流的速度梯度是对称的，可先把黏性耗散的被积式化为速度梯度的平方。再利用不可压缩势流的各速度分量都是调和函数，把这个平方写成散度。

### 从耗散体积分得到边界积分

记流动区域为 $V$，其边界为 $\partial V$，外法向单位矢量为 $\mathbf n$，动力黏度 $\eta$ 为常量。以 $\partial_k$ 表示对直角坐标 $x_k$ 的偏导，重复指标求和。不可压缩流体因黏性耗散而产生的动能变化率为

$$
\dot E_{\mathrm{kin}}
=-\frac{\eta}{2}\int_V(\partial_kv_i+\partial_iv_k)
                         (\partial_kv_i+\partial_iv_k)\,dV.
$$

势流满足 $\partial_kv_i=\partial_iv_k$，因此

$$
\dot E_{\mathrm{kin}}=-2\eta\int_V(\partial_kv_i)(\partial_kv_i)\,dV.
$$

由梯度对称性和不可压缩条件 $\partial_kv_k=0$ 可知

$$
\partial_k\partial_k v_i
=\partial_k\partial_i v_k
=\partial_i(\partial_k v_k)=0.
$$

于是乘积求导给出

$$
(\partial_kv_i)(\partial_kv_i)
=\partial_k(v_i\partial_kv_i)-v_i\partial_k\partial_kv_i
=\frac12\partial_k\partial_k(v_iv_i).
$$

应用散度定理，记 $v^2=\mathbf v\cdot\mathbf v$、$d\mathbf S=\mathbf n\,dS$，得到

$$
\boxed{
\dot E_{\mathrm{kin}}=-\eta\oint_{\partial V}\nabla v^2\cdot d\mathbf S.
}
$$

若将耗散率定义为单位时间损失的动能，则其值为 $-\dot E_{\mathrm{kin}}$，由原来的平方体积分可知它非负。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Putting $\partial v_{i}/\partial x_{k} = \partial v_{k}/\partial x_{i}$ and integrating once by parts, we find

$$
\dot {E} _ {\mathrm{kin}} = - 2 \eta \int \left(\frac {\partial v _ {i}}{\partial x _ {k}}\right) ^ {2} \mathrm{d} V = - 2 \eta \int v _ {i} \frac {\partial v _ {i}}{\partial x _ {k}} \mathrm{d} f _ {k},
$$

or

$$
\dot {E} _ {\mathrm{kin}} = - \eta \int \mathbf {g r a d} v ^ {2} \cdot \mathrm{df}.
$$

---
