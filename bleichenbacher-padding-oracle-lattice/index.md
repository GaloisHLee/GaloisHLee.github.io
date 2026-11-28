# Bleichenbacher 攻击的格视角：从 Padding Oracle 到有界模方程


一个解密端只回答“格式对不对”，为什么足以恢复 RSA 明文？Bleichenbacher 攻击的关键是：对密文乘上一个公开可计算的因子，就能让解密端检查未知明文的一个已知倍数。正响应随后变成区间约束，也可以写成共享未知数的有界模方程。

这篇笔记沿着这条方程链重建原始自适应攻击和格解释。编码给出的界是精确的；需要多少正响应样本，依赖采样模型；格算法是否恢复，还取决于基和误差方向。把这三件事分开，才能读懂文献里的 16 bit、40/80 个样本，以及 LLL 后为什么还需要 Babai。

<!--more-->

## 两个固定字节给出了什么

先区分原始消息 \(M\)、编码后的整数 \(m\) 和密文 \(c\)。RSA 公钥为 \((N,e)\)，私钥指数记为 \(d_{\mathrm{RSA}}\)，避免与后面的格维度混用。定义

$$
L=\operatorname{bitlength}(N),\qquad k=\left\lceil\frac{L}{8}\right\rceil,\qquad B=2^{8(k-2)},\qquad c=m^e\bmod N.
$$

\(k\) 是模数的字节长度；只有当位数恰好填满字节时，才有 \(L=8k\)。下面不把这两个量默认等同。

[RFC 8017 §7.2.1](https://datatracker.ietf.org/doc/html/rfc8017#section-7.2.1) 定义的 EME-PKCS1-v1_5 编码为

$$
\mathrm{EM}=\mathtt{00}\,\Vert\,\mathtt{02}\,\Vert\,\mathrm{PS}\,\Vert\,\mathtt{00}\,\Vert\,M,
\qquad m=\operatorname{OS2IP}(\mathrm{EM}).
$$

\(\mathrm{EM}\) 共 \(k\) 字节；\(\mathrm{PS}\) 至少有 8 个字节，全部非零；消息长度至多为 \(k-11\)。将编码按 256 进位展开：

$$
\begin{aligned}
m&=\sum_{j=0}^{k-1}\mathrm{EM}[j]256^{k-1-j}\\
 &=2\cdot256^{k-2}+\sum_{j=2}^{k-1}\mathrm{EM}[j]256^{k-1-j}.
\end{aligned}
$$

后面的和位于 \([0,256^{k-2})\)，因此

$$
\boxed{2B\le m\lt 3B.}
$$

这个区间只用了前两个字节。它没有用到 PS 的非零条件，也没有检查分隔符。记整数前缀集合为 \(\mathcal P=\{2B,\ldots,3B-1\}\)，完整格式集合为 \(\mathcal V\)，则 \(\mathcal V\subsetneq\mathcal P\)。前缀正确是完整格式正确的必要条件。

### 分隔符检查还会丢掉多少样本

在 \(\mathcal P\) 中均匀选取整数，剩余 \(k-2\) 个字节均匀分布。设 \(r=255/256\)。完整格式要求最前面的 8 个 PS 字节非零，且后面的 \(k-10\) 个字节中至少出现一个零。第一个零作为分隔符，后面的消息可以含零，也可以为空。所以

$$
\boxed{\eta_k:=\Pr[\text{完整格式}\mid\text{前缀正确}]=r^8(1-r^{k-10})=r^8-r^{k-2}.}
$$

也可以按 PS 长度 \(p\) 直接计数：

$$
\begin{aligned}
|\mathcal V|&=\sum_{p=8}^{k-3}255^p256^{k-3-p}\\
 &=256^{k-3}\sum_{p=8}^{k-3}r^p\\
 &=256^{k-2}(r^8-r^{k-2}).
\end{aligned}
$$

除以 \(|\mathcal P|=B=256^{k-2}\)，得到同一个比例。这也核对了“分隔符可以位于最后一个字节”这个边界。

| \(k\)，字节 | 对应的整字节位数 | \(\eta_k\) | 收集同样数量正响应的成本倍率 \(1/\eta_k\) |
|---|---|---|---|
| 64 | 512 | 0.184637 | 5.416 |
| 128 | 1024 | 0.358475 | 2.790 |
| 256 | 2048 | 0.599129 | 1.669 |

常见误算是把有限和替换成无限和，得到 \(r^8\approx0.9692\)。这相当于让编码后面无限延长，几乎必然遇到分隔符，删掉了有限长度真正造成的损失。1024 位的整字节例子中，没有分隔符的条件概率为 \(r^{118}\approx0.630\)，远大于前 8 字节出现零的概率 \(1-r^8\approx0.031\)。

\(\eta_k\) 随 \(k\) 增大而上升，趋向 \(r^8\)。它并非与模数长度无关的常数；后面讨论 oracle 成本时必须保留它。这个计数针对完整的编码格式，协议若另加消息长度、版本号或其他检查，接受率还可能改变。

## 不知道明文，也能让服务器检查它的倍数

oracle 的输入是**密文**。先写清楚两个模型，令 \(x=c'^{\,d_{\mathrm{RSA}}}\bmod N\)：

$$
\begin{aligned}
\mathcal O_{\mathrm{pre}}(c')=1&\iff x\in\mathcal P,\\
\mathcal O_{\mathrm{fmt}}(c')=1&\iff x\in\mathcal V.
\end{aligned}
$$

完整格式 oracle 的正响应也给出前缀区间约束；它的负响应不能推出前缀错误。后面建格只使用正响应，因此两种 oracle 都能提供所需约束，采集速率不同。

攻击者拿到 \(c\)，选择已知乘子 \(s\)，构造

$$
\begin{aligned}
c_s&=c\,s^e\bmod N\\
 &=(ms)^e\bmod N,\\
c_s^{\,d_{\mathrm{RSA}}}\bmod N&=ms\bmod N.
\end{aligned}
$$

这里用的是指数运算对乘法的保持：\((ms)^e=m^es^e\)。它不保持加法，不能称为 \(\mathbb Z_N\) 上的环同态。

攻击者既没有计算出 \(m\)，也没有预先制造一个格式正确的明文。他制造的是一个明文为 \(ms\bmod N\) 的密文，再让服务器判断这个未知值是否落入接受集合。

### 正响应的密度与一次响应的信息量

记

$$
\rho=\frac BN,\qquad w=\log_2\frac NB.
$$

假设 \(\gcd(m,N)=1\)，并在 \(\mathbb Z_N\) 上均匀采样 \(s\)，则乘以 \(m\) 是一个置换，\(ms\bmod N\) 均匀。因此这个模型下

$$
p_{\mathrm{pre}}=\rho,\qquad p_{\mathrm{fmt}}=\rho\eta_k.
$$

若限定 \(s\in\mathbb Z_N^*\)，精确的前缀接受概率则是

$$
\frac{|\mathcal P\cap\mathbb Z_N^*|}{\varphi(N)},
$$

不能仍写成完全相等的 \(B/N\)。对由大素数组成的 RSA 模数，两者的差异很小。若目标本身不互素，\(\gcd(c,N)\) 已经暴露非平凡因子；本文聚焦互素目标。

在常见的 \(L=8k\) 情形，\(2^{8k-1}\le N\lt 2^{8k}\)，所以

$$
2^{-16}\lt \rho\le2^{-15},\qquad 15\le w\lt 16.
$$

“约 \(2^{-16}\)”是密度尺度，不是固定概率。收集 \(n\) 个独立随机采样得到的正响应，期望成本为

$$
\mathbb E[Q_n]=\frac{n}{\rho}\quad\text{或}\quad\frac{n}{\rho\eta_k}.
$$

一次 oracle 响应仍然只有一个 bit。一个罕见正事件对应的约束可把候选集压到原来的约 \(\rho\)，这与“每次调用泄漏 16 bit”完全不同：要遇到这个正事件，通常先付出了数万次调用。

## 原始攻击怎样维护一组区间

[Bleichenbacher 1998](https://yurichev.org/Bleich1/bleichenbacher98.pdf) §3.1 的算法可以看成一个反复求逆像、取交集的过程。服务器告诉攻击者某个未知倍数落进了接受窗口；攻击者把窗口拉回到原明文的坐标，再与此前的全部约束相交。§3.2 对这个过程分别给出正确性证明和启发式查询成本分析，下面也把这两部分分开。

### 先把攻击对象固定为 m₀

如果目标密文已知是合法加密，直接令 \(s_0=1\)、\(c_0=c\)。否则选择可逆的 \(s_0\)，查询 \(cs_0^e\bmod N\)，直到收到正响应，随后固定

$$
m_0=ms_0\bmod N,\qquad c_0=cs_0^e\bmod N=m_0^e\bmod N.
$$

\(m_0\) 仍然未知，但正响应保证 \(m_0\in[2B,3B-1]\)。后续每个乘子 \(s_i\) 都相对于同一个 \(c_0\)：发出的密文是 \(c_0s_i^e\bmod N\)，被检查的明文是 \(m_0s_i\bmod N\)。不要把 \(s_i\) 误当成对前一个查询密文再乘一次；初始盲化也只在最后撤销。

用闭整数区间的集合 \(\mathcal M_i\) 表示候选，记其并集为 \(C_i\)。初始状态和不变量为

$$
\mathcal M_0=\{[2B,3B-1]\},\qquad
C_i=\bigcup_{[a,b]\in\mathcal M_i}([a,b]\cap\mathbb Z),\qquad m_0\in C_i.
$$

这里 \([a,b]\) 的实数宽度为 \(b-a\)，整数个数为 \(b-a+1\)。只剩一个区间和只剩一个整数不同：\(\{[a,b]\}\) 在 \(a\lt b\) 时还不能终止。

对完整格式 oracle，区间状态保留的是前缀必要条件，没有编码“PS 全部非零、分隔符存在”等额外限制。因此它可以包含实际格式不合规的候选。负响应也不能直接把前缀正确的候选删掉；下面采用原算法的正响应更新。

### 从一次正响应推导所有商分支

固定一个得到正响应的正整数乘子 \(s\)。令 \(y=m_0s\bmod N\)，则存在唯一的真商 \(q=\lfloor m_0s/N\rfloor\)，满足

$$
m_0s=qN+y,\qquad 2B\le y\le3B-1.
$$

攻击者知道 \(s\)，不知道 \(y\) 和 \(q\)。先假设某个商 \(q\)，把窗口平移 \(qN\)，再除以 \(s\)：

$$
\begin{aligned}
2B\le m_0s-qN\le3B-1
&\iff 2B+qN\le m_0s\le3B-1+qN\\
&\iff \frac{2B+qN}{s}\le m_0\le\frac{3B-1+qN}{s}.
\end{aligned}
$$

因为 \(m_0\) 是整数，这个商对应的逆像分支为

$$
I_q(s)=\left[
\left\lceil\frac{2B+qN}{s}\right\rceil,
\left\lfloor\frac{3B-1+qN}{s}\right\rfloor
\right]\cap\mathbb Z.
$$

所有商分支的并集才是该乘子接受窗口的完整逆像：

$$
\begin{aligned}
T_s&=\{x\in[0,N)\cap\mathbb Z:2B\le xs\bmod N\le3B-1\}\\
 &=[0,N)\cap\bigcup_{q\in\mathbb Z}I_q(s).
\end{aligned}
$$

不同商表示产品绕过了不同次数的模数。只取一个看起来合理的商，会把其他合法分支漏掉；这就是候选必须允许区间并集的原因。

### 商的范围由两个产品区间相交得来

现在加入旧区间 \(m_0\in[a,b]\)。可能的产品落在 \([as,bs]\)，而商 \(q\) 对应的接受窗口是 \([2B+qN,3B-1+qN]\)。它们要有交集，必须同时满足

$$
as\le3B-1+qN,\qquad 2B+qN\le bs.
$$

移项并使用商的整数性，得到有限的枚举范围：

$$
\boxed{
q_{\min}=\left\lceil\frac{as-3B+1}{N}\right\rceil,
\qquad q_{\max}=\left\lfloor\frac{bs-2B}{N}\right\rfloor.}
$$

这一步检测的是**实数产品区间能否相交**。即使商在这个范围内，交集也未必含有一个形如 \(xs\) 的整数产品，仍要做下一步的取整；若 \(q_{\min}\gt q_{\max}\)，整个旧区间与这个正响应不相容。

对每个可能的商，保留

$$
\begin{aligned}
L_q&=\max\left(a,\left\lceil\frac{2B+qN}{s}\right\rceil\right),\\
U_q&=\min\left(b,\left\lfloor\frac{3B-1+qN}{s}\right\rfloor\right).
\end{aligned}
$$

当 \(L_q\le U_q\) 时加入 \([L_q,U_q]\)，否则丢弃。对全部旧区间重复，最后合并重叠或相邻的整数区间。

于是，成功乘子 \(s_i\) 的整步更新为

$$
\boxed{C_i=C_{i-1}\cap T_{s_i}.}
$$

这不只是“真值不会丢失”。两个方向都可以核对：若旧候选 \(x\) 满足前缀条件，取其真实商 \(\lfloor xs_i/N\rfloor\)，它一定被枚举，且 \(x\) 落在相应整数交集中；反过来，若 \(x\) 落在某个保留区间，就有 \(2B\le xs_i-qN\le3B-1\)。由于 \(0\le2B\le3B-1\lt N\)，这个差正是标准模余数，故 \(x\in T_{s_i}\)。

初始正响应保证 \(m_0\in C_0\)，每个后续正响应保证 \(m_0\in T_{s_i}\)，归纳便得所有 \(i\) 都有 \(m_0\in C_i\)。这个证明没有依赖独立性或随机分布。对完整格式 oracle，它证明的是这些前缀必要条件保留真值；并未声称已经利用全部格式信息。

### 分支变窄，与分支变少是两件事

对固定商，在取整及与旧区间相交之前，分支宽度为

$$
\frac{3B-1+qN}{s}-\frac{2B+qN}{s}=\frac{B-1}{s}.
$$

因此每个固定商分支至多包含

$$
\left\lfloor\frac{B-1}{s}\right\rfloor+1=\left\lceil\frac Bs\right\rceil
$$

个整数。这个上界针对固定商的分支；合并多个分支之后，不能无条件给整个候选集合套同一个上界。

商区间的实数跨度则为

$$
\frac{bs-2B}{N}-\frac{as-3B+1}{N}=\frac{s(b-a)+B-1}{N}.
$$

所以，一个旧区间需要枚举的商数量满足

$$
\#\{q\}\le\left\lfloor\frac{s(b-a)+B-1}{N}\right\rfloor+1.
$$

初始区间的宽度为 \(B-1\)，于是第一轮的分支数尺度为 \(O(1+s_1B/N)\)。乘子越大，每条分支越窄，可能的商却越多。**一个很大的成功乘子，不等于已经确定了唯一明文。**

对单个旧区间，还得到一个实用的充分条件：

$$
s(b-a)+B-1\lt N\quad\Longrightarrow\quad\text{至多一个可能的商。}
$$

如果此时 oracle 给出正响应，那么真商必存在，更新只需保留那个商的交集。这个条件说明：旧区间足够窄时，可以增加乘子来压窄分支，同时仍保持商的歧义很小。

### 第一次搜索：为什么从 N/(3B) 开始

原算法 Step 2.a 从

$$
s_1=\left\lceil\frac{N}{3B}\right\rceil
$$

开始逐个递增查询，直到正响应。这个起点之前有一段可证明的无效区域：若 \(m_0\in[2B,3B-1]\)，且整数乘子满足 \(2\le s\lt N/(3B)\)，则

$$
m_0s\lt3Bs\lt N,\qquad m_0s\ge4B\gt3B-1.
$$

产品尚未回绕，又已经越过接受窗口，因此必定失败。\(s=1\) 是例外，但它只是重新检查 \(c_0\)，没有增加约束。起点 \(\lceil N/(3B)\rceil\) 表示不再被这个论证排除，并不保证那个乘子一定成功。

当后续仍有多个区间时，Step 2.b 从 \(s_{i-1}+1\) 开始继续扫描。每一个正响应都用前面的完整交集公式更新 \(C_i\)，所以旧查询的作用保存在状态里。失败查询在这一版本中不用于前缀排除：完整格式失败可能只是分隔符检查失败。

### 单区间搜索：把未知明文反过来变成乘子窗口

进入 Step 2.c 时，\(\mathcal M_{i-1}=\{[a,b]\}\)，但 \(a\lt b\)。现在假设下一次产品的商为 \(q\)，不再固定 \(s\) 枚举所有商，而是反过来固定商，求哪些乘子有机会成功。

区间 \([as,bs]\) 与 \([2B+qN,3B-1+qN]\) 相交，仍然要求

$$
as\le3B-1+qN,\qquad bs\ge2B+qN.
$$

这一次除以已知的 \(a,b\)，得到乘子窗口

$$
\boxed{
\left\lceil\frac{2B+qN}{b}\right\rceil
\le s\le
\left\lfloor\frac{3B-1+qN}{a}\right\rfloor.}
$$

原论文写成 \((2B+qN)/b\le s\lt(3B+qN)/a\)。对整数 \(a,s\)，严格上界等价于 \(as\le3B-1+qN\)，所以这里的 floor 保留了同一个整数边界。若下界超过上界，直接增加 \(q\)，不需要发出任何 oracle 查询。

为什么选这个窗口能提高命中率？设 \(A_q=2B+qN\)。若真值 \(m_0\) 已知，指定商 \(q\) 的真实接受乘子区间会是

$$
J_q(m_0)=\left[\frac{A_q}{m_0},\frac{A_q+B-1}{m_0}\right].
$$

攻击者不知道 \(m_0\)，只能构造包含它的外层区间

$$
S_q(a,b)=\left[\frac{A_q}{b},\frac{A_q+B-1}{a}\right],
\qquad J_q(m_0)\subseteq S_q(a,b).
$$

当 \([a,b]\) 较窄，这个外层区间把查询聚集到了真正接受区间的附近。其两段实数长度为

$$
\begin{aligned}
|J_q(m_0)|&=\frac{B-1}{m_0},\\
|S_q(a,b)|&=\frac{B-1}{a}+\frac{A_q(b-a)}{ab}.
\end{aligned}
$$

第二项显示旧区间的不确定性如何扩大搜索窗口。\(b-a\) 很小时，外层窗口可能只含一两个整数乘子；查询就不再像在整个模数空间里随机碰撞。

这两个实数长度的比值只能帮助理解几何。真实 \(J_q\) 依赖未知 \(m_0\)，整数格点的位置也影响命中，不能把它直接当成已知成功概率。商 \(q\) 只是搜索假设：oracle 的正响应不会告诉攻击者真商；除非已经证明商唯一，成功后仍须按所有可能的商执行完整更新。

### 商的起点怎样推动乘子接近翻倍

原算法选取的商搜索起点为

$$
q_{\mathrm{start}}=
\left\lceil\frac{2(bs_{i-1}-2B)}N\right\rceil.
$$

枚举 \(q=q_{\mathrm{start}},q_{\mathrm{start}}+1,\ldots\)，对每个商扫描上一节的整数乘子窗口，直到收到正响应。

这个带系数 2 的起点在做什么，可以直接从乘子下界推出。因为 \(qN\ge2(bs_{i-1}-2B)\)，有

$$
\begin{aligned}
s_i&\ge\frac{2B+qN}{b}\\
 &\ge2s_{i-1}-\frac{2B}{b}\\
 &\ge2s_{i-1}-1.
\end{aligned}
$$

最后一步用了旧候选仍位于初始区间内，因此 \(b\ge2B\)。乘子确实至少接近翻倍；\(s_{i-1}\gt1\) 时也自动比上一次成功乘子大。

于是，新的固定商分支宽度有上界

$$
\operatorname{width}(I_q(s_i))
\le\frac{B-1}{2s_{i-1}-1},
$$

相对于上一轮分支宽度包络 \((B-1)/s_{i-1}\)，这个上界接近一半。这解释了原文“每轮大致减半”的设计意图。

但当前真实旧区间可能早已因多次交集变得比这个包络窄得多，所以这个计算没有证明 \(b_i-a_i\le(b_{i-1}-a_{i-1})/2\)。实际收缩还取决于整数端点、成功乘子以及交集位置；有时收缩更多，有时同一候选集合不变。严格成立的是乘子的下界、固定商分支的宽度界和 \(C_i\subseteq C_{i-1}\)。

### 一个从两条区间到单点的完整算例

使用 \(N=100003\)、\(B=1000\)，模拟 oracle 只接受余数 \([2000,2999]\)。为了核对响应，测试端持有 \(m_0=2020\)；区间算法只使用 oracle bit，不使用这个真值。这里的 \(B\) 并非 PKCS#1 字节编码给出的幂，模数也不是生成的 RSA 密钥：这是整数区间机制的教学例。

初始候选为 \([2000,2999]\)，第一次搜索从 \(\lceil100003/3000\rceil=34\) 开始。扫描至 \(s_1=150\) 才得到正响应：

$$
2020\cdot150=303000=3\cdot100003+2991.
$$

攻击者看不到这里的商 3。由整个旧区间推导，必须枚举

$$
q_{\min}=\left\lceil\frac{2000\cdot150-2999}{100003}\right\rceil=3,
\qquad
q_{\max}=\left\lfloor\frac{2999\cdot150-2000}{100003}\right\rfloor=4.
$$

两条整数逆像为

$$
\begin{aligned}
I_3(150)&=\left[\left\lceil\frac{302009}{150}\right\rceil,
\left\lfloor\frac{303008}{150}\right\rfloor\right]=[2014,2020],\\
I_4(150)&=\left[\left\lceil\frac{402012}{150}\right\rceil,
\left\lfloor\frac{403011}{150}\right\rfloor\right]=[2681,2686].
\end{aligned}
$$

因此 \(\mathcal M_1=\{[2014,2020],[2681,2686]\}\)，两个分支合计 13 个候选。已知一次正响应，仍然不能知道真值在哪一条。

继续从 151 扫描，下一次正响应出现在 \(s_2=249\)：\(2020\cdot249=5\cdot100003+2965\)。对第一条旧区间，商只能为 5，其交集为

$$
\begin{aligned}
[2014,2020]\cap
\left[\left\lceil\frac{502015}{249}\right\rceil,
\left\lfloor\frac{503014}{249}\right\rfloor\right]
&=[2017,2020].
\end{aligned}
$$

对第二条旧区间，商的下界为
\(\lceil(2681\cdot249-2999)/100003\rceil=7\)，上界却为
\(\lfloor(2686\cdot249-2000)/100003\rfloor=6\)，因此整条分支被排除。现在只剩一个区间，包含四个整数，开始单区间定向搜索。

后两轮的商起点、乘子窗口与更新可以全部列出：

| 旧区间 | 上次成功乘子 | 商起点 \(q_{\mathrm{start}}\) | 首个商的整数乘子窗口 | 正响应后的区间 |
|---|---|---|---|---|
| \([2017,2020]\) | 249 | \(\lceil1001960/100003\rceil=11\) | \([546,546]\) | \([2019,2020]\) |
| \([2019,2020]\) | 546 | \(\lceil2201840/100003\rceil=23\) | \([1140,1140]\) | \([2020,2020]\) |

例如第三轮的乘子窗口实际为

$$
\left[\left\lceil\frac{1102033}{2020}\right\rceil,
\left\lfloor\frac{1103032}{2017}\right\rfloor\right]=[546,546].
$$

这两次测试都在第一个候选乘子上成功。测试端的响应和整数端点分别核对为

$$
\begin{aligned}
2020\cdot546&=1102920=11\cdot100003+2887,\\
\left[\left\lceil\frac{1102033}{546}\right\rceil,
\left\lfloor\frac{1103032}{546}\right\rfloor\right]&=[2019,2020],\\
2020\cdot1140&=2302800=23\cdot100003+2731,\\
\left[\left\lceil\frac{2302069}{1140}\right\rceil,
\left\lfloor\frac{2303068}{1140}\right\rfloor\right]&=[2020,2020].
\end{aligned}
$$

逐轮穷举 \([2000,2999]\) 中的整数，并保留满足所有已接受乘子前缀条件的值，得到的集合与这四次区间更新完全相等。查询计数也是实际逐次记录的：Step 2.a 为 117 次，Step 2.b 为 99 次，后两轮各 1 次，合计 218 次；其中有四个正响应。这个例子展示了搜索状态的变化，不给出真实 RSA 参数下的性能估计。

### 将更新公式落实为精确整数运算

下面只实现得到正响应后的区间更新。`intervals` 用整数闭端点，`s` 是本轮成功乘子；没有浮点除法，也没有把搜索时假设的一个商当成唯一商。

```python
def ceildiv(n, d):
    assert d > 0
    return -((-n) // d)


def narrow(intervals, s, N, B):
    assert s > 0 and B > 0 and N > 3 * B - 1
    pieces = []
    for a, b in intervals:
        q_min = ceildiv(a * s - (3 * B - 1), N)
        q_max = (b * s - 2 * B) // N
        for q in range(q_min, q_max + 1):
            lo = max(a, ceildiv(2 * B + q * N, s))
            hi = min(b, (3 * B - 1 + q * N) // s)
            if lo <= hi:
                pieces.append((lo, hi))
    pieces.sort()
    merged = []
    for lo, hi in pieces:
        if merged and lo <= merged[-1][1] + 1:
            old_lo, old_hi = merged[-1]
            merged[-1] = (old_lo, max(old_hi, hi))
        else:
            merged.append((lo, hi))
    return merged
```

`q_min/q_max` 对应产品窗口相交，`lo/hi` 对应整数逆像与旧区间相交，`merged` 只压缩集合表示。合并相邻整数区间不会增加候选：\([a,b]\cap\mathbb Z\) 和 \([b+1,c]\cap\mathbb Z\) 的并集恰为 \([a,c]\cap\mathbb Z\)。

当实际状态为 \(\mathcal M_i=\{[a,a]\}\) 时，先检查 \(a^e\bmod N=c_0\)，再恢复 \(m=as_0^{-1}\bmod N\)，并核对 \(m^e\bmod N=c\)。空候选集则意味着 oracle 响应、实现或模型至少有一个不一致；不能从中编造一个明文。

### 原论文的查询成本用了哪些近似

到这里，商范围、整数更新和真值不丢失都是精确结论。原论文 §3.2 的查询数则依赖分布假设。

前期需要盲化、第一次成功乘子，以及通常很少几轮多区间搜索。论文按随机碰撞密度估算每次成功搜索需要 \(1/p_{\mathrm{fmt}}\) 次查询。它进一步用新旧短区间近似随机分布的模型，估算区间数量 \(\omega_i=|\mathcal M_i|\) 的尺度为

$$
\omega_i\ \lesssim\ 1+2^{i-1}s_i\rho^i.
$$

这个估计里的 1 保留必含真值的分支；额外分支来自大约 \(s_i\rho\) 条新逆像与此前候选区间偶然相交。若在长度 \(B\) 的初始窗口内近似均匀放置一条新分支，它与 \(\omega_{i-1}\) 条旧分支相交的概率尺度为 \(\omega_{i-1}(1/s_i+1/s_{i-1})\)：这是新旧宽度之和除以初始窗口宽度的估计。反复用这种覆盖近似，才得到论文中的几何衰减表达式，不能将其当作无条件的整数上界。

例如按该表达式代入 \(s_2\approx2/p_{\mathrm{fmt}}\)，额外项为 \(4\rho^2/p_{\mathrm{fmt}}=4\rho/\eta_k\)。在 \(\rho\approx2^{-16}\)、\(\eta_{128}\approx0.3585\) 下约为 \(1.70\times10^{-4}\)。模型因此预测：额外分支通常很快消失。它没有证明每个实例第二轮都只剩一个区间；实现必须查看真实的 \(\mathcal M_i\)，而且按同一个表达式代入时不能漏掉这个因子 2。

进入单区间阶段后，原文指出真实乘子区间宽度为 \((B-1)/m_0\)，约在 \(1/3\) 到 \(1/2\) 之间；外层窗口包含它。把各个商对应窗口的小数位置视为近似随机，便预期隔几个商就能找到可查询的整数乘子。商的枚举是本地计算，不等于 oracle 调用。

论文随后将定向乘子的前缀命中率估为约 \(1/2\)，再乘完整格式的条件比例 \(\eta_k\)，得到每轮约 \(2/\eta_k\) 次 oracle 调用。这个 \(1/2\) 不是由窗口包含关系证明的常数；定向选择后的字节分布也未必等于均匀前缀模型。它与“宽度大致减半”一样，属于原文的启发式成本分析。

若按每轮大致减半估计，并粗略用 \(8k\) 作为需要消除的不确定位数上界，后期约为 \(8k\cdot2/\eta_k\) 次查询。再加上前三次昂贵成功搜索的估计，得到原文的式子：

$$
\mathbb E[Q]\approx\frac3{p_{\mathrm{fmt}}}+\frac{16k}{\eta_k}.
$$

第一项的“3”计数的是模型中的前期成功搜索，不是整次攻击只有三个正响应；若目标本来合法，还可以省略盲化搜索。第二项包含之后多轮成功收缩，实际轮数还受进入单区间时的宽度影响。

以 \(k=128\)、\(\rho\approx2^{-16}\)、\(\eta_k\approx0.3585\) 代入，两项分别约为 \(5.48\times10^5\) 和 \(5.71\times10^3\)。论文 §6 的自建 oracle 实验在 512/1024 位实例上报告约 30 万到 200 万次查询；这些历史结果与正确性证明、以及单个实例的查询轨迹，是不同层次的证据。

区间法的收益因此可以定位得很具体：它不仅累计已接受查询的约束，还用当前区间决定下一次在哪里查询。批处理格方法可以改写这些约束的表示，但若仍随机采样乘子，就没有自动继承这一部分定向搜索带来的成本优势。

## 把成功查询留下来：共享未知数的模方程

换一个表示方法。收集一批正响应乘子 \(s_1,\ldots,s_n\)，每一个都给出

$$
\boxed{m_0s_i-q_iN=2B+\varepsilon_i,\qquad 0\le\varepsilon_i\lt B.}
$$

其中 \(m_0\) 是全部方程共享的未知数，\(q_i=\lfloor m_0s_i/N\rfloor\) 是每个样本独有的未知商，\(\varepsilon_i\) 是窄窗口内的未知残差。限制 \(0\le\varepsilon_i\lt B\) 才是正响应带来的内容；没有这个限制，等式只是模运算的重写。

令窗口中心 \(h=5B/2\)，并定义

$$
\nu_i=m_0s_i-q_iN-h=\varepsilon_i-\frac B2,
\qquad -\frac B2\le\nu_i\lt \frac B2.
$$

中心化把单坐标的最坏误差从 \(B\) 降到 \(B/2\)。这个已知中心随后成为 CVP 的目标坐标。

这具有 [Boneh–Venkatesan 研究的 Hidden Number Problem](https://crypto.stanford.edu/~dabo/abstracts/dhmsb.html)（HNP）的典型形状：已知乘子，关于同一个未知数的乘积近似值，误差有界。这里的对应为

| HNP 类对象 | 本例 |
|---|---|
| 共享未知数 | \(m_0\) |
| 已知乘子 | 正响应对应的 \(s_i\) |
| 已知近似值 | 每个样本都相同的 \(h\) |
| 模数与误差 | \(N\)；\(|\nu_i|\le B/2\) |

但不能直接照搬标准随机 HNP 的结论：\(N\) 是复合数，\(s_i\) 经过接受条件筛选，近似值全部固定，而且攻击者可以自适应选乘子。称它为 HNP 类约束，说明了构造方法；这本身不是恢复定理。

### “大约需要 L/16 个样本”从哪里来

对可逆的 \(s_i\)，集合

$$
\mathcal W_i=\{x\in\mathbb Z_N:xs_i\bmod N\in\mathcal P\}
$$

精确地含 \(B\) 个整数，因为乘以 \(s_i\) 是置换。可是，多个这样的集合如何相交，不能由各自大小决定：重复同一个乘子，不会产生新约束。

若额外采用“不同约束对错误候选近似独立覆盖”的随机模型，错误候选数的尺度为

$$
C\rho^n,
$$

其中 \(C\) 是初始候选数量。未知目标可粗取 \(C\approx N\)；已知目标前缀正确，可取 \(C\approx B\)。令这个估计远小于 1，会得到

$$
n\gtrsim\frac{\log_2 C}{w},\qquad w=\log_2(N/B).
$$

名义上用 \(\log_2N\approx L\)、\(w\approx16\)，就是常见的 \(n\sim L/16\)。若使用前缀先验，则估计约少一个样本。

这里精确的是单集合的计数，启发式的是多集合交集的大小。这不是必要下界，也不保证某个样本数之后目标唯一，更不保证 LLL 或 Babai 找到它。后面的格几何估计还需要另一组条件。

## 逐坐标构造精确的 CVP

[Nguyen 的 Public-Key Cryptanalysis](https://www.di.ens.fr/~pnguyen/PubSantanderNotes.pdf) §7.2 给出了这一攻击的格解释。下面保留它的构造思路，同时用实际的 \(B/N\) 重推缩放，避免把 \(B\approx N/65536\) 写成精确等式。

固定使用**行格基**约定：格点由整数行系数乘基矩阵得到。要把所有模方程放在一起，选择

$$
E=\begin{pmatrix}
\rho&s_1&s_2&\cdots&s_n\\
0&N&0&\cdots&0\\
0&0&N&\cdots&0\\
\vdots&\vdots&&\ddots&\vdots\\
0&0&0&\cdots&N
\end{pmatrix},\qquad \Lambda=\{zE:z\in\mathbb Z^{n+1}\}.
$$

首行把一个共享系数同时送入全部样本坐标；后面的对角行让每个商独立抵消一个 \(N\)。因此

$$
\begin{aligned}
v&=(m_0,-q_1,\ldots,-q_n)E\\
 &=(\rho m_0,m_0s_1-q_1N,\ldots,m_0s_n-q_nN)\\
 &=(\rho m_0,2B+\varepsilon_1,\ldots,2B+\varepsilon_n)\in\Lambda.
\end{aligned}
$$

商的系数是 \(-q_i\)。基里用 \(+N\) 没有问题，负号由整数系数承担；若既写 \(+N\)，又把系数写成 \(+q_i\)，乘积就错了。

### 为什么第一个坐标要用 B/N

后面的坐标已由 oracle 限制在宽度 \(B\) 的窗口中。第一个坐标要携带 \(m_0\)，又不能让其 \(N\) 级别的范围压过这些误差。选 \(\rho=B/N\)，便有

$$
0\le\rho m_0\lt B.
$$

取已知目标

$$
t=\left(\frac B2,h,\ldots,h\right),
$$

则

$$
\begin{aligned}
v-t&=\left(\rho m_0-\frac B2,\nu_1,\ldots,\nu_n\right),\\
\|v-t\|_2^2&=\left(\rho m_0-\frac B2\right)^2+\sum_{i=1}^n\nu_i^2\\
 &\le\frac{(n+1)B^2}{4}.
\end{aligned}
$$

这样就得到一个维度 \(D=n+1\) 的 closest vector problem：寻找靠近 \(t\) 的格点，希望它就是 \(v\)。为了与一般 HNP 构造对照，第一个坐标只用了 \(m_0\in[0,N)\) 的粗先验；已知 \(m_0\in[2B,3B)\) 时，还可以利用这个先验调节首坐标，当前选择并未声称最优。

行列式直接沿首列展开：

$$
\boxed{\det\Lambda=\rho N^n=BN^{n-1}.}
$$

\(N^n/65536\) 是把 \(\rho\) 固定为 \(2^{-16}\) 后的另一种缩放约定。它与上式近似，但不是同一个精确格。

### 一个能逐项检查的代数例

用 \(N=101\)、\(B=4\)、\(m_0=9\) 展示构造。这是有界模方程的代数例，\(101\) 不是 RSA 合数，也没有足够字节容纳 PKCS#1 编码。

选择 \((s_1,s_2,s_3)=(57,46,91)\)。产品展开为

$$
9\cdot57=5\cdot101+8,\qquad
9\cdot46=4\cdot101+10,\qquad
9\cdot91=8\cdot101+11.
$$

三个余数都在 \([8,12)\)。所以 \(q=(5,4,8)\)、\(\varepsilon=(0,2,3)\)，并且

$$
\begin{aligned}
(9,-5,-4,-8)E&=\left(\frac{36}{101},8,10,11\right),\\
t&=(2,10,10,10),\\
v-t&=\left(-\frac{166}{101},-2,0,1\right),\\
\|v-t\|_2^2&=\frac{166^2}{101^2}+4+0+1\\
 &=\frac{78561}{10201}\approx7.7013.
\end{aligned}
$$

最坏范数平方界为 \(B^2D/4=16\)，实际值确实更小。行列式为 \(4\cdot101^2=40804\)。这里还可以穷举全部 101 个候选，核对三条接受约束确实只留下 9：

```python
N, B = 101, 4
ss = [57, 46, 91]
survivors = [
    x for x in range(N)
    if all(2 * B <= x * s % N < 3 * B for s in ss)
]
assert survivors == [9]
```

这个例子的唯一性来自穷举，不来自“样本数足够”的口头判断。恢复格点后，由 \(v_0=36/101\) 读出 \(m_0=v_0/\rho=9\)。

### 清分母要同时缩放基和目标

整数约简器不能直接接收 \(B/N\)。一个精确办法是将基和目标统一乘 \(N\)：

$$
\widehat E=NE,\qquad\widehat t=Nt,\qquad\widehat v=Nv.
$$

这是整体相似缩放：距离乘 \(N\)，\(D\) 维行列式乘 \(N^D\)，最近点关系不变。仅放大某一列，会改变欧氏几何。

对应的核心构造可以直接写成整数：

```python
def cvp_instance(N, accepted_multipliers):
    k = (N.bit_length() + 7) // 8
    assert k >= 11
    B = 1 << (8 * (k - 2))
    n = len(accepted_multipliers)
    basis = [[B] + [N * s for s in accepted_multipliers]]
    for i in range(n):
        row = [0] * (n + 1)
        row[i + 1] = N * N
        basis.append(row)
    target = [N * B // 2] + [5 * N * B // 2] * n
    return basis, target, B
```

缩放后的第一个坐标是 \(\widehat v_0=Bm_0\)。候选必须能整除 \(B\)，才可按这个约定读出整数明文。这个精确版本的元素可能比固定 \(2^{17}\) 缩放的演示版本大；同维度并不意味着约简耗时相同。

## Embedding 多了一个维度，也多了候选陷阱

上述构造是 CVP：\(v\) 接近已知目标 \(t\)，并不是在寻找一个本来就特别短的格点。想让约简器直接看到误差，可以把目标放进基里。选正参数 \(\tau\)，构造

$$
E_{\mathrm{emb}}=
\begin{pmatrix}
E&0\\
t&\tau
\end{pmatrix}.
$$

维度为 \(n+2\)，行列式为

$$
\det\Lambda_{\mathrm{emb}}=\tau\det\Lambda=\tau BN^{n-1}.
$$

用整数系数 \((m_0,-q_1,\ldots,-q_n,-1)\) 相乘，便得到

$$
u_{\mathrm{emb}}=(v-t,-\tau),\qquad
\|u_{\mathrm{emb}}\|_2^2=\|v-t\|_2^2+\tau^2.
$$

这就是 Kannan embedding 的基本动作，另可对照阅读 [Surin–Cohney 的教程](https://eprint.iacr.org/2023/032)。这里的中心化首坐标和缩放已明确定义，不能直接套另一个基约定的坐标读取公式。

若 \(\tau=B\)，行列式为 \(B^2N^{n-1}\)。但原格还包含

$$
(N,-s_1,\ldots,-s_n)E=(B,0,\ldots,0),
$$

所以 embedding 格中也有无信息向量 \((B,0,\ldots,0,0)\)，长度恰为 \(B\)。而目标向量的长度至少为 \(B\)，误差非零时更长。**对这个参数选择，一个只返回最短向量的 oracle 并不直接返回明文。**

有时目标向量会出现在约简基的第二行，但这个位置没有保证。实际需要扫描候选、搜索短向量组合，或调整 embedding 参数和表示；不能把修复固定成“改读 `basis[1]`”。Embedding 是把目标误差纳入短向量搜索的手段，恢复仍需条件与候选识别。

### 按构造读坐标，再用 RSA 检查

若候选 \(z\) 的最后坐标为 \(-\tau\)，就有机会将它解释成 \((v-t,-\tau)\)。若最后坐标为 \(+\tau\)，先取 \(-z\)。归一化后应读为

$$
\widetilde m_0=\frac1\rho\left(z_0+\frac B2\right).
$$

注意加回了目标首坐标。这里的 \(z_0\) 是误差坐标，CVP 输出的 \(v_0\) 则是格点坐标，两者不能混用。

不论使用哪个构造，最终都要检查

$$
\widetilde m_0\in\mathbb Z\cap[0,N),\qquad
\widetilde m_0^{\,e}\bmod N=c_0.
$$

只检查采样不等式不足以确认明文。RSA 再加密关系通过后，才做 \(m=\widetilde m_0s_0^{-1}\bmod N\)。去盲化后还可核对 \(m^e\bmod N=c\)。最后坐标正确、向量较短或在某一行，都只是候选条件。

## 样本够多，为什么还不一定恢复

计数给出了一个样本尺度，格的行列式给出了另一个几何尺度。还需要回答两个问题：目标格点是否为唯一最近点？当前算法能否找到它？

### 行列式能给出的几何尺度

对 \(D\) 维格，Gaussian heuristic（GH）使用体积为一份基本胞腔的球半径作为长度尺度：

$$
\mathrm{GH}(\Lambda)=
\frac{\Gamma(D/2+1)^{1/D}}{\sqrt\pi}(\det\Lambda)^{1/D}
\sim\sqrt{\frac{D}{2\pi e}}(\det\Lambda)^{1/D}.
$$

它来自球体积与行列式的比较。在这里把它用作竞争格点的体积尺度，是启发式；前面已经构造了非零向量 \((B,0,\ldots,0)\)，所以精确地有 \(\lambda_1(\Lambda)\le B\)。当 GH 大于 \(B\) 时，它已知会高估最短向量长度，不能当作这个特殊格的可靠 \(\lambda_1\) 预测。

令 \(\ell=\log_2N\)，与整数位长 \(L\) 区分；令 \(\Delta=(\det\Lambda)^{1/D}\)。由 \(D=n+1\) 和 \(\rho=2^{-w}\)，

$$
\log_2\Delta=\frac{n\ell-w}{D}=\ell-\frac{\ell+w}{D}.
$$

再令 \(\gamma=\tfrac12\log_2(2\pi e)\approx2.0471\)。将 GH 的渐近式与最坏目标距离 \(B\sqrt D/2\) 比较，有

$$
\log_2\frac{\mathrm{GH}}{B\sqrt D/2}
\approx w+1-\gamma-\frac{\ell+w}{D}.
$$

于是，距离小于 GH 的尺度比较给出

$$
D\gtrsim\frac{\ell+w}{w+1-\gamma},
$$

其中要求分母为正。若连球体积常数也省去，使用 \(\sqrt D\,\Delta\)，就得到粗估 \(D\gtrsim(\ell+w)/(w+1)\)。再忽略分子里的 \(w\)，名义上取 \(w\approx16\)，才出现文献里的 \(D\gg L/17\)。

这些变形解释了常数的来源，没有建立成功概率。尤其 \(\gg\) 本来就含有安全余量，不能把它改读成一个精确临界整数。

### 唯一最近点的充分条件

设 \(R=\|t-v\|_2\)，\(\lambda_1(\Lambda)\) 为最短非零格向量长度。若

$$
R\lt \frac{\lambda_1(\Lambda)}2,
$$

则 \(v\) 是唯一最近点。证明只用三角不等式：对任何其他格点 \(v'\)，

$$
\|t-v'\|_2\ge\|v-v'\|_2-\|t-v\|_2
\ge\lambda_1-R\gt R.
$$

这是一个精确的充分条件，既不是必要条件，也没有涉及 Babai。将 \(\lambda_1\) 替换为 GH，才得到 \(R\lt \mathrm{GH}/2\) 的启发式诊断。使用最坏距离时，对应

$$
D\gtrsim\frac{\ell+w}{w-\gamma}.
$$

为了和原笔记的数字对照，下表仅作名义代入 \(\ell=L\)、\(w=16\)，列的是**实数维度尺度 \(D\)**。实际样本数为 \(n=D-1\)，再按具体算法和成功率选择整数及余量。

| 比较方式 | \(L=512\) | \(L=1024\) | 性质 |
|---|---|---|---|
| \(R\) 对 \(\sqrt D\Delta\) | 31.06 | 61.18 | 粗几何估计 |
| \(R\) 对 GH | 35.31 | 69.55 | 含球体积常数的启发式 |
| \(R\) 对 GH/2 | 37.84 | 74.54 | 启发式替换唯一性充分条件 |

约 61、70、75 的差别主要由保留哪些常数决定，但接近某个历史实验数，并不足以证明该常数是算法真实阈值。这里的 \(\lambda_1\le B\) 还说明：把最坏距离 \(B\sqrt D/2\) 代入真实的半最短向量条件，并不能给出恢复证书。球形唯一性条件可能很保守，表中的 GH/2 行应保留为体积尺度对照。

还有一个容易漏掉的范围区别：\(R\) 使用了不可见的真格点 \(v\)。实验中知道测试明文，可以计算这个距离；真实攻击中，拿到一个尚未通过再加密检查的候选，只能测量该候选的距离，不能把它当作真误差来证明攻击必成。

### nearest plane 还要看误差方向

LLL 或 BKZ 输出约简基，Babai nearest plane 在这个基上求一个近似 CVP 解。设基为 \(b_1,\ldots,b_D\)，Gram–Schmidt 正交化为 \(b_1^*,\ldots,b_D^*\)，真误差为 \(e_t=t-v\)。一个恢复 \(v\) 的充分条件是

$$
\left|\frac{\langle e_t,b_i^*\rangle}{\|b_i^*\|_2^2}\right|\lt \frac12,
\qquad i=1,\ldots,D.
$$

可以沿 Babai 的逆序步骤证明：假设更高层的整数系数已正确减去，剩余格点沿 \(b_i^*\) 的系数是整数；上述误差投影不足半格，舍入便得到那个整数。逐层归纳，全部系数正确。

因此，更保守的球形充分条件为

$$
\|e_t\|_2\lt \frac12\min_i\|b_i^*\|_2.
$$

这里出现的是**最小 GS 长度**。只知道 \(R\) 小于某个 GH 比例，没有说明误差是否处在这个基的舍入区域内。最短向量唯一性、格基质量和误差方向，是三个不同对象。

同样，LLL 对首向量的经典最坏界，例如常用参数下 \(\|b_1\|\le2^{(D-1)/2}\lambda_1\)，不是 Babai 对当前目标的恢复保证。约简分析中的 root-Hermite factor 也不能直接写成 Babai 的 CVP 近似比。

## Babai 要看什么：GS 范数与 Seysen 的边界

原笔记进一步追问：既然实际用的是 Babai，能否通过“更均衡的基”降低恢复所需样本数？这个问题需要先把两个不同的界拆开。

### 输出距离的界，不等于恢复真值的界

Babai 对任意目标输出 \(v_{\mathrm B}\)，最终残差可在 GS 方向上展开为

$$
t-v_{\mathrm B}=\sum_{i=1}^D\theta_i b_i^*,\qquad |\theta_i|\le\frac12.
$$

因为这些方向正交，

$$
\boxed{\|t-v_{\mathrm B}\|_2\le
\frac12\sqrt{\sum_{i=1}^D\|b_i^*\|_2^2}.}
$$

这是**输出距离**的上界。上一节的投影条件则检查它是否输出某个特定的真格点，不能互相替代。

GS 长度乘积等于行列式，故 AM–GM 给出

$$
\begin{aligned}
\prod_{i=1}^D\|b_i^*\|_2&=\det\Lambda,\\
\sum_{i=1}^D\|b_i^*\|_2^2&\ge D(\det\Lambda)^{2/D}=D\Delta^2.
\end{aligned}
$$

等号要求全部 GS 长度相等。于是 \(\sqrt D\Delta/2\) 是这个形式的上界表达式的下限；它不是算法误差的下界，也不保证固定格存在能达到等号的整数基。

相对于渐近 GH，该下限的比例为

$$
\frac{\sqrt D\Delta/2}{\sqrt{D/(2\pi e)}\Delta}=\frac{\sqrt{2\pi e}}2\approx2.066.
$$

即便 GS profile 很平，这个最坏输出上界也不足以推出恢复真点。评估某个约简基时，至少应直接测量 \(\sum_i\|b_i^*\|^2\)、\(\min_i\|b_i^*\|\)，并在已知真值的实验中检查误差投影和再加密结果。

### Seysen measure 约束的是非正交性

令对偶基 \(b_i^\vee\) 满足 \(\langle b_i,b_j^\vee\rangle=\delta_{ij}\)。Seysen 的目标量为

$$
S(E)=\sum_{i=1}^D\|b_i\|_2^2\|b_i^\vee\|_2^2\ge D.
$$

下界来自 Cauchy–Schwarz，等号对应正交基。整数基变换

$$
b_i' =b_i+a b_j\quad(i\ne j,\ a\in\mathbb Z)
$$

使对偶基相应变为

$$
(b_j^\vee)'=b_j^\vee-a b_i^\vee,
$$

其他原基、对偶基向量保持原值。改变的是原基的第 \(i\) 个向量与对偶基的第 \(j\) 个向量。直接展开交叉内积有

$$
\langle b_i+a b_j,b_j^\vee-a b_i^\vee\rangle=0-a+a-0=0.
$$

其余配对也仍满足 Kronecker delta。经典 size reduction 用这类变换压低局部 GS 系数；Seysen reduction 则按原基与对偶基的共同目标选择变换。

但“小 \(S\)”不等于“GS 长度平衡”。考虑

$$
E=\begin{pmatrix}1&0\\0&100\end{pmatrix},\qquad
E^\vee=\begin{pmatrix}1&0\\0&1/100\end{pmatrix}.
$$

它完全正交，而且

$$
S(E)=1^2\cdot1^2+100^2\cdot(1/100)^2=2,
$$

已达到最小值，但 GS 长度是 1 和 100，差了两个数量级。这里的范数平方和为 10001，而行列式给出的 AM–GM 下限仅为 200。

更一般地，对一个向量缩放 \(b_i\mapsto a_i b_i\)，对应对偶向量缩放为 \(b_i^\vee\mapsto b_i^\vee/a_i\)，其 \(S\) 的乘积项不变。这说明 \(S\) 衡量非正交性，不直接衡量长度尺度的均衡；这种逐向量缩放说明指标性质，并非声称它保持原来的格。

所以，“Seysen 降低 \(S\) → GS 变平 → Babai 成功 → 样本减少”不能作为已证链条。它可以成为实验假设，实验需要测量中间量，不能只用一个指标替代整条恢复路径。

## 把预测放回实验

这里有三种来源的实验：文献的历史报告、随原始笔记提供且本次复跑的教学演示，以及原笔记报告的 reducer 比较。它们使用不同参数和实现，不能放在一起当作同一个成功率曲线。

### 40/80 是历史实验数

Nguyen 的讲义 §7.2，印刷页 40，报告使用 NTL，对约简基运行 Babai；约简包括 LLL 和 blocksize 10/20 的 BKZ。其量级为：

| 模数位数 | 正响应样本量级 | CVP 维度量级 | 按每样本 65536 次摊算的查询量 | 文献中的运行时间量级 |
|---|---|---|---|---|
| 512 | 40 | 41 | 2,621,440 | 数秒 |
| 1024 | 80 | 81 | 5,242,880 | 数分钟 |

这些是历史实现结果，既不是当代机器上的计时，也不是“40 或 80 必然足够”的定理。表中的查询量还使用了名义前缀接受率 \(2^{-16}\)。真实 \(N/B\) 和完整格式比例都会改变样本采集成本。

在这些参考参数上，格方法没有改善原始攻击的查询数。原因是原始算法进入单区间阶段后，能定向选择乘子；简单批处理格方法仍支付随机碰撞的成本。不过，这不支持“原始算法只要常数个正响应，所以格方法查询必然差 \(\Theta(k)\)”的结论：原始算法还有随长度增加的后续收缩轮数。

### 教学模型实际检查了什么

原笔记的 `bleichenbacher_lattice_demo.py` 使用固定种子 `0xC0FFEE`，生成 128/192/256 位的小 RSA 模数，目标是已编码的消息。它采用 prefix oracle，跳过初始盲化；调用 fplll 做 LLL，再用精确有理数 GS 和 Babai 求候选，最后检查 RSA 再加密关系。

模拟服务器持有 \(m\)，可以用 \(ms\bmod N\) 计算相同的 oracle bit，省去每次私钥指数运算。攻击者只看到这个 bit；乘子 \(s\) 本来就是攻击者选择的公开量。模拟加速保留了数学响应，却不能代表远程服务器的吞吐量、网络时间或侧信道噪声。

本次在 macOS arm64、Python 3.14.3、fplll 5.5.0 环境中运行原脚本，三个结果与笔记记录一致；下面的首个成功位置仍限定于这套实现和固定实例：

| 位数 | \(k\) | 首次验证通过的 \(n\) | 维度 | \(w=\log_2(N/B)\) | 样本池大小 | 采完整个池的实际查询数 |
|---|---|---|---|---|---|---|
| 128 | 16 | 9 | 10 | 15.32 | 22 | 847,638 |
| 192 | 24 | 14 | 15 | 15.15 | 26 | 942,188 |
| 256 | 32 | 17 | 18 | 15.81 | 30 | 1,703,160 |

程序先采完整个池，再按池的前 \(n\) 个乘子扫描样本数。因此程序输出的

```text
128 bit: n=9,  queries=346761, RECOVERED m
192 bit: n=14, queries=507332, RECOVERED m
256 bit: n=17, queries=965124, RECOVERED m
```

其中 `queries` 实际按 \(\lfloor Q_{\mathrm{pool}}n/n_{\mathrm{pool}}\rfloor\) 摊算。例如 \(847638\cdot9/22=346761\)。它没有记录第 9 次正响应发生时的实际停止计数；整次运行的采样成本则是池查询数。把摊算值写成“实际只查询了 346761 次”会改变结果的含义。

另外，原脚本使用的整数格为

$$
E_{\mathrm{demo}}=2^{17}
\begin{pmatrix}
2^{-16}&s_1&\cdots&s_n\\
0&N&&0\\
\vdots&&\ddots&\\
0&0&&N
\end{pmatrix},\qquad
t_{\mathrm{demo}}=(N,2^{17}h,\ldots,2^{17}h).
$$

所以候选首坐标是 \(2m\)，按 `vec[0] // 2` 恢复；这是固定 \(2^{-16}\) 缩放，与本文精确 \(B/N\) 构造不同。它仍是一个有效的 CVP 实例，但首坐标误差为 \(m/2^{16}-N/2^{17}\)，应按实际 \(N\) 估计，不能无条件套用 \(B\sqrt D/2\) 的界。

脚本还均匀抽取 20 万个前缀正确的整数，测量完整格式比例：

| \(k\) | 通过数 / 200,000 | 观测比例 | 精确计数预测 \(\eta_k\) |
|---|---|---|---|
| 16 | 4,443 | 0.022215 | 0.022494 |
| 24 | 10,359 | 0.051795 | 0.051677 |
| 32 | 15,958 | 0.079790 | 0.079960 |

这些观测与有限长度公式吻合。使用相同数量的随机正响应样本，完整格式 oracle 的期望采集成本倍率分别约为 44.46、19.35、12.51。这个倍率是均匀采样模型的结果，不能保证换成完整格式 oracle 后，条件分布改变的样本在同一 \(n\) 下仍有相同恢复成功率。

同样，9/14/17 是各自固定实例、固定样本池中的首个成功位置，没有给出跨实例成功率。不能据此称 Babai 几乎精确求解了 CVP，或断言 GH 比例为 2 是真实恢复门槛。若要估计阈值，应重复生成独立实例，记录实际停止计数和每个 \(n\) 的验证成功率。

与笔记配套的脚本可按以下方式复跑；需要 Python 和 PATH 上的 fplll：

```bash
python3 -I bleichenbacher_lattice_demo.py 128
python3 -I bleichenbacher_lattice_demo.py 192
python3 -I bleichenbacher_lattice_demo.py 256
```

换 reducer 或改基之后，仍应保留同样的再加密判据。成功判据来自 RSA 关系，不来自约简器是否正常退出。

### Seysen 比较实验的负结果能解释到哪里

原笔记还用 `blaster_vs_fplll.py` 比较 fplll 和 BLASter；下面保留其报告，**本次未重跑这组实验**。

笔记所测试的 BLASter 实现无法直接接收教学格中约 145/209/273 bit 的大整数元素：报告了 int64 存储限制，以及用 float64 SVD 检查秩时，将满秩整数基判成秩不足的现象。这些是该实现与测试配置的限制，不能写成任何 Seysen 实现都不适用。

整数基的秩可以独立核对。对于这类三角形基，非零对角已经证明满秩；若使用模素数消元，发现一个素数下满秩，也足以证明整数行列式非零。仅仅把浮点秩函数改成“总返回满秩”，并不适用于任意输入。

为了让元素装入测试实现，配套脚本改用 59 位参数和 2 bit 名义窗口。更具体地，\(B=2^{57}\)，\(N\) 在 \((3B,2^{59})\) 中选择奇数，隐藏值在 \([2B,3B)\) 中选取；它没有生成 RSA 模数，也没有保证 \(N\) 为素数。这是一个 surrogate HNP 实验，不能只说“唯一变化是泄漏位数，难度完全一样”。

每个样本数测试 6 个实例，原笔记报告如下：

| \(n\) | fplll LLL | fplll BKZ-20 | BLASter size reduction | BLASter Seysen | BLASter Seysen + BKZ-20 |
|---|---|---|---|---|---|
| 80 | 0/6 | 2/6 | 0/6 | 0/6 | 0/6 |
| 96 | 0/6 | 0/6 | 0/6 | 0/6 | 0/6 |
| 112 | 0/6 | 1/6 | 0/6 | 0/6 | 0/6 |
| 128 | 0/6 | 1/6 | 0/6 | 0/6 | 0/6 |
| 144 | 0/6 | 1/6 | 0/6 | 0/6 | 0/6 |

在 \(n=112\) 的前四个实例上，报告的

$$
\log_2\sqrt{\sum_i\|b_i^*\|_2^2}
$$

均值为：fplll LLL 64.91、fplll BKZ-20 64.87、BLASter size reduction 66.49、BLASter Seysen 66.56、BLASter Seysen + BKZ-20 66.60。该量越大，前面的 Babai 输出距离上界越差；这里约差 1.6 bit，约为三倍量级。

这组结果没有支持“打开 Seysen 就能降低样本阈值”。它也没有证伪精确算术下的 Seysen 方法：样本很少，整体成功率低，测试实现还有数值限制；笔记中的 float64 转整型探针支持进一步检查实现精度，但不足以单独证明全部成功率差异的因果机制。

更有价值的实验问题是：在同一个已核对正确的格上，约简前后 \(S\)、GS 范数平方和、最小 GS 长度、真误差投影分别如何变化？最终再加密成功率是否提高？这些中间量能把“指标变好”与“恢复变好”之间尚未成立的推论暴露出来。

## 这个模型能迁移到哪里

现在可以压缩整个构造链：

$$
\begin{aligned}
\text{正响应}&\Longrightarrow 2B\le m_0s_i\bmod N\lt 3B\\
&\Longrightarrow m_0s_i-q_iN=h+\nu_i,\quad |\nu_i|\le B/2\\
&\Longrightarrow v\in\Lambda,\quad \|v-t\|\le B\sqrt{n+1}/2.
\end{aligned}
$$

前两步来自编码和模运算；最后一步是显式格构造。接下来是否唯一、是否被 Babai 找到，要另行检查。这种“共享未知系数加有界误差”的结构，才是它与其他 HNP 类攻击的共同点。

例如 ECDSA 满足 \(s_i^{\mathrm{sig}}k_i\equiv h_i+r_i d\pmod q\)。若 nonce \(k_i\) 有可用近似，写成

$$
k_i\equiv (s_i^{\mathrm{sig}})^{-1}h_i+(s_i^{\mathrm{sig}})^{-1}r_i d\pmod q,
$$

就能对共享私钥 \(d\) 建立类似约束。这里的已知乘子是 \((s_i^{\mathrm{sig}})^{-1}r_i\)，不是把消息项 \(r_i^{-1}h_i\) 直接当作私钥乘子；具体基仍由泄漏模型决定。

Coppersmith 的对象则是小根 \(f(x)\equiv0\pmod N\)。它通常用多项式的移位和幂构造格，再从约简得到的多项式提取根。本例用未知明文和商作为格点系数，将误差变成到目标的距离。两者都用格约简，却不能据此交换适用条件。

[Manger 对 RSA-OAEP 的攻击](https://www.iacr.org/archive/crypto2001/21390229.pdf)提供另一种对照：oracle 区分解密整数是否跨过 \(2^{8(k-1)}\) 这个阈值。它的自适应区间搜索结构与狭窄窗口碰撞不同。这里不从“响应只有一个 bit”推断二者有相同查询成本，也不把它简化成对原始明文的一次普通二分查找。

### 并行样本需要什么共同对象

[The 9 Lives of Bleichenbacher's CAT](https://yuval.yarom.org/pdfs/RonenGGSWY19.pdf)（2019）由 Ronen、Gillham、Genkin、Shamir、Wong、Yarom 撰写。论文 §VII 讨论同一 RSA 密钥下的并行查询：先做部分自适应攻击，再通过格合并信息。它不是把所有查询都变成完全非自适应采样。

如果几个 oracle 使用相同 \(N\) 和目标，正响应确实可以形成关于同一个 \(m_0\) 的约束。无关密钥之间没有这个共同方程，不能直接汇入同一个基；带噪 oracle 还可能产生错误约束，也不能靠“多加几行”自动解决。并行化、噪声处理和格表示是三个独立的设计问题。

### 真正需要关闭的是可区分的解密行为

[RFC 8017 §7.2.2](https://datatracker.ietf.org/doc/html/rfc8017#section-7.2.2) 要求避免让攻击者区分不同解密失败，包括错误消息和时间等信息。统一一段错误文本并不足以覆盖整个实现：后续协议处理若仍泄漏有效性，predicate 仍然存在。反过来，改变前缀、换窗口中心或让近似值随查询变化，也不自动消除 HNP 类结构。

这次重建留下的判断是：编码把未知明文的倍数限制在一个窄窗口，乘法关系把窗口变成有界模方程，格把共享未知数集中到一个对象里。原始算法利用自适应选择降低碰撞成本，批处理构造则让约束组合更直观。行列式可以帮助选择实验参数，恢复是否成立仍应由定义清楚的算法条件和 RSA 校验回答。

## 参考资料

- [RFC 8017：PKCS #1 v2.2](https://datatracker.ietf.org/doc/html/rfc8017)，§7.2.1 编码，§7.2.2 解码与不可区分的失败行为。
- [Bleichenbacher（1998）：Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://yurichev.org/Bleich1/bleichenbacher98.pdf)，§3 的原始算法及成本分析，§6 的实验。
- [Nguyen（2008 讲义 / 2009 出版）：Public-Key Cryptanalysis](https://www.di.ens.fr/~pnguyen/PubSantanderNotes.pdf)，§7.2，印刷页 37–40。不同版本宜按标题和公式定位。
- [Surin、Cohney：A Gentle Tutorial for Lattice-Based Cryptanalysis，ePrint 2023/032](https://eprint.iacr.org/2023/032)，HNP 与 embedding 的对照阅读。
- [Boneh、Venkatesan（1996）：Hardness of Computing the Most Significant Bits of Secret Keys in Diffie-Hellman and Related Schemes](https://crypto.stanford.edu/~dabo/abstracts/dhmsb.html)，HNP 的来源。
- [Manger（2001）：A Chosen Ciphertext Attack on RSA-OAEP](https://www.iacr.org/archive/crypto2001/21390229.pdf)，阈值 oracle 的对照。
- [Seysen（1993）：Simultaneous Reduction of a Lattice Basis and its Reciprocal Basis](https://doi.org/10.1007/BF01202355)。
- [Ducas、Pulles、Stevens：Towards a Modern LLL Implementation，ePrint 2025/774](https://eprint.iacr.org/2025/774) 与 [BLASter 源码](https://github.com/ludopulles/BLASter)，用于理解原笔记的实现比较；本文不从其负结果推断算法的普遍优劣。
- [Ronen 等（2019）：The 9 Lives of Bleichenbacher's CAT](https://yuval.yarom.org/pdfs/RonenGGSWY19.pdf)，§VII 的同密钥并行攻击。

实验材料来自原始研究笔记 `Bleichenbacher-Lattice-Notes.md` 及配套的 `bleichenbacher_lattice_demo.py`、`blaster_vs_fplll.py`。本文复跑了前三组教学演示；Seysen 比较表保留为原笔记报告。编码计数、精确缩放、代数例和充分条件则在正文中重新展开。

