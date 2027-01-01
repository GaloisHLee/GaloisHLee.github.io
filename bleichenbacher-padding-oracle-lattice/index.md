# Bleichenbacher 攻击的格视角：从 Padding Oracle 到有界模方程


解密端只回答“格式对不对”，为什么足以恢复 RSA 明文？Bleichenbacher 攻击的支点在于利用密文乘法探测明文。对密文乘上一个公开因子，就能让解密端检验未知明文的已知倍数，而每次正响应既能化作明文的区间约束，也可以写成共享未知数的有界模方程。

本文沿着这条线索展开原始自适应攻击与格约简视角。编码范围给出精确的代数约束，正响应的查询开销取决于采样模型，而格算法能否恢复明文还要看约简基质量与误差方向。把这三层拆开，文献里反复出现的 16 bit 泄漏、40/80 个样本以及 LLL 之后为何仍需 Babai，各自的位置才会清晰。

<!--more-->

## 两个固定字节给出了什么

先区分原始消息 \(M\)、编码后的整数 \(m\) 与密文 \(c\)。RSA 公钥记为 \((N,e)\)，私钥指数写作 \(d_{\mathrm{RSA}}\)，以免与后文的格维度混淆。定义

$$
L=\operatorname{bitlength}(N),\qquad k=\left\lceil\frac{L}{8}\right\rceil,\qquad B=2^{8(k-2)},\qquad c=m^e\bmod N.
$$

其中 \(k\) 是模数的字节长度，仅当模数恰好填满整字节时才有 \(L=8k\)，下文不默认这两个量相等。

[RFC 8017 §7.2.1](https://datatracker.ietf.org/doc/html/rfc8017#section-7.2.1) 定义的 EME-PKCS1-v1_5 编码为

$$
\mathrm{EM}=\mathtt{00}\,\Vert\,\mathtt{02}\,\Vert\,\mathrm{PS}\,\Vert\,\mathtt{00}\,\Vert\,M,
\qquad m=\operatorname{OS2IP}(\mathrm{EM}).
$$

\(\mathrm{EM}\) 共 \(k\) 字节，其中填充串 \(\mathrm{PS}\) 至少有 8 个非零字节，消息 \(M\) 长度至多为 \(k-11\)。将编码按 256 进制展开得

$$
\begin{aligned}
m&=\sum_{j=0}^{k-1}\mathrm{EM}[j]256^{k-1-j}\\
 &=2\cdot256^{k-2}+\sum_{j=2}^{k-1}\mathrm{EM}[j]256^{k-1-j}.
\end{aligned}
$$

尾部的和落在 \([0,256^{k-2})\)，因此

$$
\boxed{2B\le m\lt 3B.}
$$

这个区间只用到了前两个字节，尚未施加 \(\mathrm{PS}\) 非零或分隔符约束。记整数前缀集合为 \(\mathcal P=\{2B,\ldots,3B-1\}\)，完整格式集合为 \(\mathcal V\)，则 \(\mathcal V\subsetneq\mathcal P\)，前缀正确只是完整格式的必要条件。

### 分隔符检查还会丢掉多少样本

在 \(\mathcal P\) 中均匀选取整数，剩余 \(k-2\) 个字节均匀分布。设 \(r=255/256\)。完整格式要求最前面的 8 个 PS 字节非零，且后面的 \(k-10\) 个字节中至少出现一个零。第一个零作为分隔符，后面的消息可以含零，也可以为空。所以

$$
\boxed{\eta_k:=\Pr[\text{完整格式}\mid\text{前缀正确}]=r^8(1-r^{k-10})=r^8-r^{k-2}.}
$$

也可以按 PS 长度 \(p\) 直接计数，得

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

常见误算是把有限和替换成无穷级数，得到 \(r^8\approx0.9692\)。这相当于默认编码可以无限延长、几乎必然撞见分隔符，抹掉了有限字节长度造成的真正损失。以 1024 位整字节模数为例，缺失分隔符的条件概率为 \(r^{118}\approx0.630\)，远高于前 8 字节出现零的概率 \(1-r^8\approx0.031\)。可见 \(\eta_k\) 随 \(k\) 增大趋向 \(r^8\)，而非与模数长度无关的常数，后文分析完整格式 oracle 的查询成本时必须保留这一因子（如果协议额外检查消息长度或版本号，接受率还会继续变化）。

## 不知道明文，也能让服务器检查它的倍数

oracle 接收的输入是**密文**。令 \(x=c'^{\,d_{\mathrm{RSA}}}\bmod N\)，先区分两种判定模型：

$$
\begin{aligned}
\mathcal O_{\mathrm{pre}}(c')=1&\iff x\in\mathcal P,\\
\mathcal O_{\mathrm{fmt}}(c')=1&\iff x\in\mathcal V.
\end{aligned}
$$

完整格式 oracle 的正响应同样满足前缀区间约束，但负响应未必意味着前缀错误。后文建格只依赖正响应，因此两种 oracle 都能提供所需方程，差别只在采集速率。

拿到密文 \(c\) 后，攻击者选取已知乘子 \(s\) 构造

$$
\begin{aligned}
c_s&=c\,s^e\bmod N\\
 &=(ms)^e\bmod N,\\
c_s^{\,d_{\mathrm{RSA}}}\bmod N&=ms\bmod N.
\end{aligned}
$$

这里用到的是幂运算对乘法的保持 \((ms)^e=m^es^e\)，并不涉及加法结构。攻击者既无需知道 \(m\)，也不必预先制造合法明文，只需拼出对应明文为 \(ms\bmod N\) 的密文，交给服务器判断这个未知值是否落入接受集合。

### 正响应的密度与一次响应的信息量

记

$$
\rho=\frac BN,\qquad w=\log_2\frac NB.
$$

假设 \(\gcd(m,N)=1\) 并在 \(\mathbb Z_N\) 上均匀采样 \(s\)，则乘以 \(m\) 是一个置换，\(ms\bmod N\) 随之均匀分布，因此

$$
p_{\mathrm{pre}}=\rho,\qquad p_{\mathrm{fmt}}=\rho\eta_k.
$$

若限定 \(s\in\mathbb Z_N^*\)，精确的前缀接受概率应写为

$$
\frac{|\mathcal P\cap\mathbb Z_N^*|}{\varphi(N)},
$$

对大素数乘积构成的 RSA 模数而言，它与 \(B/N\) 几乎没有差别。若目标密文本身不与 \(N\) 互素，直接求 \(\gcd(c,N)\) 就已经分解模数了，下文默认 \(\gcd(m,N)=1\)。

在常见的 \(L=8k\) 情形下，\(2^{8k-1}\le N\lt 2^{8k}\)，所以

$$
2^{-16}\lt \rho\le2^{-15},\qquad 15\le w\lt 16.
$$

“约 \(2^{-16}\)”指的是密度量级而非固定概率。若通过独立随机采样收集 \(n\) 个正响应，期望查询数为

$$
\mathbb E[Q_n]=\frac{n}{\rho}\quad\text{或}\quad\frac{n}{\rho\eta_k}.
$$

单次 oracle 响应本身仍只携带 1 bit 信息。一个罕见的正响应确实可以把候选空间压缩到约 \(\rho\) 倍，但这和“每次调用泄漏 16 bit”完全是两回事，因为换取这个正响应往往已经消耗了数万次无效查询。

## 原始攻击怎样维护一组区间

[Bleichenbacher 1998](https://yurichev.org/Bleich1/bleichenbacher98.pdf) §3.1 的算法可以视作反复求逆像并取交集的过程。服务器告知某个未知倍数落入接受窗口后，攻击者将窗口拉回原明文坐标，再与历史约束求交。§3.2 随后分别给出了正确性证明与启发式查询成本分析，下面也按这两条线展开。

### 先把攻击对象固定为 m₀

如果目标密文已知是合法加密，直接取 \(s_0=1\)、\(c_0=c\)。否则挑选可逆的 \(s_0\) 查询 \(cs_0^e\bmod N\) 直到命中正响应，随后固定

$$
m_0=ms_0\bmod N,\qquad c_0=cs_0^e\bmod N=m_0^e\bmod N.
$$

此时 \(m_0\) 仍未知，但已确定 \(m_0\in[2B,3B-1]\)。后续每个乘子 \(s_i\) 都相对于同一个 \(c_0\) 计算，发出的密文是 \(c_0s_i^e\bmod N\)，对应明文为 \(m_0s_i\bmod N\)，切忌在上一轮查询密文上累乘，初始盲化留到最后一步撤销。

用闭整数区间的集合 \(\mathcal M_i\) 维护候选，记其整数并集为 \(C_i\)，初始状态与不变量为

$$
\mathcal M_0=\{[2B,3B-1]\},\qquad
C_i=\bigcup_{[a,b]\in\mathcal M_i}([a,b]\cap\mathbb Z),\qquad m_0\in C_i.
$$

这里 \([a,b]\) 的实数宽度为 \(b-a\)，包含 \(b-a+1\) 个整数，因此只剩单个区间 \(\{[a,b]\}\) 且 \(a\lt b\) 时还不能终止。对完整格式 oracle 而言，区间状态只追踪前缀必要条件，没有编码 \(\mathrm{PS}\) 非零或分隔符存在，负响应也不能用来删减前缀候选，因此下文只依据正响应更新状态。

### 从一次正响应推导所有商分支

固定一个得到正响应的正整数乘子 \(s\)。令 \(y=m_0s\bmod N\)，则存在唯一的真实商 \(q=\lfloor m_0s/N\rfloor\) 满足

$$
m_0s=qN+y,\qquad 2B\le y\le3B-1.
$$

攻击者知道 \(s\)，不知道 \(y\) 和 \(q\)。先固定某个候选商 \(q\)，把接受窗口平移 \(qN\) 再除以 \(s\)，有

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

所有商分支取并才构成该乘子接受窗口的完整逆像

$$
\begin{aligned}
T_s&=\{x\in[0,N)\cap\mathbb Z:2B\le xs\bmod N\le3B-1\}\\
 &=[0,N)\cap\bigcup_{q\in\mathbb Z}I_q(s).
\end{aligned}
$$

不同商对应乘积 \(m_0s\) 绕过模数 \(N\) 的不同圈数。只取一个看起来合理的商必然漏掉其他合法分支，这就是候选状态必须维护区间并集的原因。

### 商的范围由两个乘积区间相交得来

加入旧区间 \(m_0\in[a,b]\) 后，可能的乘积落在 \([as,bs]\)，而商 \(q\) 对应的接受窗口为 \([2B+qN,3B-1+qN]\)。两者相交当且仅当

$$
as\le3B-1+qN,\qquad 2B+qN\le bs.
$$

移项并利用商的整数性，得到有限的枚举范围

$$
\boxed{
q_{\min}=\left\lceil\frac{as-3B+1}{N}\right\rceil,
\qquad q_{\max}=\left\lfloor\frac{bs-2B}{N}\right\rfloor.}
$$

这一步检测的是**实数乘积区间能否相交**。即使 \(q\) 落在该范围内，交集也未必含有一个形如 \(xs\) 的整数乘积，仍要做下一步取整；若 \(q_{\min}\gt q_{\max}\)，则整个旧区间与本次正响应不相容。

对每个可能的商取交，保留

$$
\begin{aligned}
L_q&=\max\left(a,\left\lceil\frac{2B+qN}{s}\right\rceil\right),\\
U_q&=\min\left(b,\left\lfloor\frac{3B-1+qN}{s}\right\rfloor\right).
\end{aligned}
$$

当 \(L_q\le U_q\) 时加入 \([L_q,U_q]\)，否则丢弃。遍历全部旧区间后，合并重叠或相邻的整数区间，整步更新便精确写成集合交

$$
\boxed{C_i=C_{i-1}\cap T_{s_i}.}
$$

这个等式双向成立。若旧候选 \(x\) 满足前缀条件，其真实商 \(\lfloor xs_i/N\rfloor\) 必然被枚举到，于是 \(x\) 会留在对应的整数交集中。反过来，若 \(x\) 落在某个保留区间里，就有 \(2B\le xs_i-qN\le3B-1\)，又因 \(0\le2B\le3B-1\lt N\)，这个差正是标准模余数，从而 \(x\in T_{s_i}\)。初始正响应保证 \(m_0\in C_0\)，后续每个正响应保证 \(m_0\in T_{s_i}\)，归纳即得对所有 \(i\) 恒有 \(m_0\in C_i\)，整个证明不依赖任何分布假设。

### 分支变窄，与分支变少是两件事

对固定商，在取整及与旧区间相交之前，单条分支的宽度为

$$
\frac{3B-1+qN}{s}-\frac{2B+qN}{s}=\frac{B-1}{s},
$$

因此每条固定商分支至多包含

$$
\left\lfloor\frac{B-1}{s}\right\rfloor+1=\left\lceil\frac Bs\right\rceil
$$

个整数（注意该上界只针对单条固定商分支，不能直接套用于合并后的多条分支）。

商区间的实数跨度则为

$$
\frac{bs-2B}{N}-\frac{as-3B+1}{N}=\frac{s(b-a)+B-1}{N},
$$

所以单个旧区间需要枚举的商数量满足

$$
\#\{q\}\le\left\lfloor\frac{s(b-a)+B-1}{N}\right\rfloor+1.
$$

初始区间的宽度为 \(B-1\)，第一轮的分支数尺度为 \(O(1+s_1B/N)\)。乘子越大，每条分支越窄，但可能的商也越多。**一个很大的成功乘子，不等于已经确定了唯一明文。**

对单个旧区间，由此还能得到一个实用的充分条件

$$
s(b-a)+B-1\lt N\quad\Longrightarrow\quad\text{至多一个可能的商。}
$$

若此时 oracle 返回正响应，真商必定唯一，更新只需保留该商对应的交集。这意味着旧区间足够窄时，可以放心增大乘子来压窄分支，同时不引入多余的商歧义。

### 第一次搜索：为什么从 N/(3B) 开始

原算法 Step 2.a 从

$$
s_1=\left\lceil\frac{N}{3B}\right\rceil
$$

开始逐个递增查询，直到命中正响应。在此之前存在一段可证明的无效区，因为当 \(m_0\in[2B,3B-1]\) 且整数乘子满足 \(2\le s\lt N/(3B)\) 时，有

$$
m_0s\lt3Bs\lt N,\qquad m_0s\ge4B\gt3B-1.
$$

乘积尚未回绕，却已经越过接受窗口，因此必定失败（\(s=1\) 是唯一例外，但它只是重测 \(c_0\)，不提供新约束）。起点 \(\lceil N/(3B)\rceil\) 正是第一个不被该论证排除的乘子。

当后续仍有多个区间时，Step 2.b 从 \(s_{i-1}+1\) 继续向上扫描，每遇到正响应便用完整交集公式更新 \(C_i\)，不利用失败查询做前缀排除。

### 单区间搜索：把未知明文反过来变成乘子窗口

进入 Step 2.c 时，\(\mathcal M_{i-1}=\{[a,b]\}\) 且 \(a\lt b\)。这时假设下一次乘积的商为 \(q\)，不再固定 \(s\) 去枚举商，而是反过来固定商 \(q\)，求哪些乘子有机会落入接受窗口。

区间 \([as,bs]\) 与 \([2B+qN,3B-1+qN]\) 相交，仍要求

$$
as\le3B-1+qN,\qquad bs\ge2B+qN.
$$

这一次除以已知端点 \(a,b\)，得到乘子窗口

$$
\boxed{
\left\lceil\frac{2B+qN}{b}\right\rceil
\le s\le
\left\lfloor\frac{3B-1+qN}{a}\right\rfloor.}
$$

原论文写成 \((2B+qN)/b\le s\lt(3B+qN)/a\)。对整数 \(a,s\)，严格上界等价于 \(as\le3B-1+qN\)，向下取整保留了完全相同的整数边界。若下界超过上界，直接递增 \(q\)，无需发出任何 oracle 查询。

为什么限定在这个窗口内能显著提高命中率？令 \(A_q=2B+qN\)。若真值 \(m_0\) 已知，指定商 \(q\) 的真实接受乘子区间是

$$
J_q(m_0)=\left[\frac{A_q}{m_0},\frac{A_q+B-1}{m_0}\right].
$$

攻击者不知道 \(m_0\)，只能构造包含它的外层区间

$$
S_q(a,b)=\left[\frac{A_q}{b},\frac{A_q+B-1}{a}\right],
\qquad J_q(m_0)\subseteq S_q(a,b).
$$

两段实数长度分别为

$$
\begin{aligned}
|J_q(m_0)|&=\frac{B-1}{m_0},\\
|S_q(a,b)|&=\frac{B-1}{a}+\frac{A_q(b-a)}{ab}.
\end{aligned}
$$

第二项刻画了旧区间宽度对搜索窗口的放大作用。一旦 \(b-a\) 压得很小，外层窗口可能只涵盖一两个整数乘子，查询便集中到了真实接受区间附近，不再像在整个模数空间里随机碰撞。

两段实数长度之比提供的是几何直觉，而非精确命中概率（真实 \(J_q\) 依赖未知的 \(m_0\)，整数点对齐也会影响命中）。实现中还需注意，这里的 \(q\) 只是构造乘子时的搜索假设，收到正响应后除非已证明商唯一，仍须对所有可能商执行完整区间更新。

### 商的起点怎样推动乘子接近翻倍

原算法选取的商搜索起点为

$$
q_{\mathrm{start}}=
\left\lceil\frac{2(bs_{i-1}-2B)}N\right\rceil.
$$

算法从 \(q=q_{\mathrm{start}}\) 起依次递增，并对每个商扫描上一节的整数乘子窗口，直到收到正响应。这个系数 2 的作用可以直接从乘子下界看出来。由 \(qN\ge2(bs_{i-1}-2B)\) 可得

$$
\begin{aligned}
s_i&\ge\frac{2B+qN}{b}\\
 &\ge2s_{i-1}-\frac{2B}{b}\\
 &\ge2s_{i-1}-1.
\end{aligned}
$$

最后一步用到旧候选仍在初始区间内，故 \(b\ge2B\)。乘子由此至少接近翻倍，且当 \(s_{i-1}\gt1\) 时自动严格大于上一轮成功乘子。新的固定商分支宽度满足

$$
\operatorname{width}(I_q(s_i))
\le\frac{B-1}{2s_{i-1}-1},
$$

相对于上一轮的分支宽度包络 \((B-1)/s_{i-1}\) 接近减半，这正是原文“每轮大致减半”的设计意图。不过实际旧区间往往早已因历史交集而窄于这一包络，因此乘子翻倍并不保证 \(b_i-a_i\le(b_{i-1}-a_{i-1})/2\)，每轮真实收缩幅度还受整数端点与交集位置左右。

### 一个从两条区间到单点的完整算例

取教学参数 \(N=100003\)、\(B=1000\)，令模拟 oracle 只接受落入 \([2000,2999]\) 的余数，测试端固定真值 \(m_0=2020\)（区间算法本身只读取 oracle 返回的 bit）。初始候选为 \([2000,2999]\)，第一次搜索从 \(\lceil100003/3000\rceil=34\) 开始，扫描至 \(s_1=150\) 才首次命中正响应，此时

$$
2020\cdot150=303000=3\cdot100003+2991.
$$

攻击者看不到这里的商 3，只能依据旧区间算出枚举范围

$$
q_{\min}=\left\lceil\frac{2000\cdot150-2999}{100003}\right\rceil=3,
\qquad
q_{\max}=\left\lfloor\frac{2999\cdot150-2000}{100003}\right\rfloor=4.
$$

对应的两条整数逆像为

$$
\begin{aligned}
I_3(150)&=\left[\left\lceil\frac{302009}{150}\right\rceil,
\left\lfloor\frac{303008}{150}\right\rfloor\right]=[2014,2020],\\
I_4(150)&=\left[\left\lceil\frac{402012}{150}\right\rceil,
\left\lfloor\frac{403011}{150}\right\rfloor\right]=[2681,2686].
\end{aligned}
$$

于是 \(\mathcal M_1=\{[2014,2020],[2681,2686]\}\)，两条分支合计 13 个候选，单凭这次正响应尚无法分辨真值落在哪一段。继续从 151 向上扫描，下一次正响应出现在 \(s_2=249\)（\(2020\cdot249=5\cdot100003+2965\)）。对第一条旧区间，商只能为 5，求交得

$$
\begin{aligned}
[2014,2020]\cap
\left[\left\lceil\frac{502015}{249}\right\rceil,
\left\lfloor\frac{503014}{249}\right\rfloor\right]
&=[2017,2020].
\end{aligned}
$$

对第二条旧区间，商的下界为 \(\lceil(2681\cdot249-2999)/100003\rceil=7\)，上界却只有 \(\lfloor(2686\cdot249-2000)/100003\rfloor=6\)，整条分支随之排除。此时只剩单个包含 4 个整数的区间，算法转入单区间定向搜索。

后两轮的商起点、乘子窗口与区间更新如下：

| 旧区间 | 上次成功乘子 | 商起点 \(q_{\mathrm{start}}\) | 首个商的整数乘子窗口 | 正响应后的区间 |
|---|---|---|---|---|
| \([2017,2020]\) | 249 | \(\lceil1001960/100003\rceil=11\) | \([546,546]\) | \([2019,2020]\) |
| \([2019,2020]\) | 546 | \(\lceil2201840/100003\rceil=23\) | \([1140,1140]\) | \([2020,2020]\) |

例如第三轮的乘子窗口实际为

$$
\left[\left\lceil\frac{1102033}{2020}\right\rceil,
\left\lfloor\frac{1103032}{2017}\right\rfloor\right]=[546,546].
$$

这两轮都在首个候选乘子上命中，测试端响应与整数端点逐项核对如下：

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

逐轮穷举 \([2000,2999]\) 中满足全部已接受乘子条件的整数，所得集合与上述四次更新完全一致。整个过程实际查询计数为 Step 2.a 共 117 次、Step 2.b 共 99 次、后两轮各 1 次，合计 218 次，其中 4 次正响应。

### 将更新公式落实为精确整数运算

下面的代码实现正响应后的区间更新。`intervals` 以整数闭端点表示，`s` 为本轮成功乘子，全程使用精确整数除法，也不将搜索假设的单一商硬编码为唯一商。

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

其中 `q_min/q_max` 对应乘积窗口相交，`lo/hi` 对应整数逆像与旧区间相交，`merged` 只压缩集合表示（相邻整数区间 \([a,b]\cap\mathbb Z\) 与 \([b+1,c]\cap\mathbb Z\) 的并集恰为 \([a,c]\cap\mathbb Z\)）。

当候选收缩为单点 \(\mathcal M_i=\{[a,a]\}\) 时，先校验 \(a^e\bmod N=c_0\)，再撤销盲化求 \(m=as_0^{-1}\bmod N\) 并复核 \(m^e\bmod N=c\)。若中途出现空候选集，说明 oracle 响应、实现或前缀模型存在不一致，需要中止排查。

### 原论文的查询成本用了哪些近似

前面关于商范围、整数更新和真值不丢失的推导都是精确的，而原论文 §3.2 的查询数估计则建立在启发式分布假设上。

前期包含盲化、首次成功乘子以及若干轮多区间搜索。论文按随机碰撞密度估计每次成功搜索耗时约 \(1/p_{\mathrm{fmt}}\) 次查询，并假设新旧短区间近似随机分布，估算出第 \(i\) 轮区间数量 \(\omega_i=|\mathcal M_i|\) 的尺度为

$$
\omega_i\ \lesssim\ 1+2^{i-1}s_i\rho^i.
$$

式中的 1 对应包含真值的分支，其余分支来自约 \(s_i\rho\) 条新逆像与旧区间的偶然相交。若在宽度为 \(B\) 的初始窗口中近似均匀投放一条新分支，它与 \(\omega_{i-1}\) 条旧分支相交的概率尺度约为 \(\omega_{i-1}(1/s_i+1/s_{i-1})\)（新旧宽度之和除以初始窗口宽度），反复迭代便得到该几何衰减式。代入 \(s_2\approx2/p_{\mathrm{fmt}}\) 时，额外项为 \(4\rho^2/p_{\mathrm{fmt}}=4\rho/\eta_k\)，在 \(\rho\approx2^{-16}\)、\(\eta_{128}\approx0.3585\) 下仅约 \(1.70\times10^{-4}\)（代入 \(i=2\) 时不能漏掉式中的因子 2）。因此模型预期额外分支会迅速消亡，但实际实现仍须检查真实的 \(\mathcal M_i\) 才能切换至单区间阶段。

进入单区间后，真实接受乘子区间宽度为 \((B-1)/m_0\)，位于 \(1/3\) 到 \(1/2\) 之间，并被外层搜索窗口覆盖。把各商对应窗口的小数对齐位置看作近似随机，只需在本地枚举少数几个商就能挑出可查询的整数乘子。论文将定向乘子的前缀命中率粗估为约 \(1/2\)，再乘完整格式的条件通过率 \(\eta_k\)，得出每轮约 \(2/\eta_k\) 次查询。这个 \(1/2\) 属于启发式估计，定向挑选后的字节分布也未必严格服从均匀前缀模型。

若再按每轮宽度大致减半、以 \(8k\) 粗估待消除的不确定位数，后期开销约为 \(8k\cdot2/\eta_k\) 次查询。加上前三次昂贵搜索，即得原论文的总查询数估计

$$
\mathbb E[Q]\approx\frac3{p_{\mathrm{fmt}}}+\frac{16k}{\eta_k}.
$$

首项里的 3 计的是前期盲化与早期非定向搜索的轮数，而非整次攻击总共只有三个正响应（若原密文本身合法，还可以省去盲化一轮）。以 \(k=128\)、\(\rho\approx2^{-16}\)、\(\eta_k\approx0.3585\) 代入，两项分别约为 \(5.48\times10^5\) 与 \(5.71\times10^3\)，原论文 §6 在 512/1024 位自建 oracle 上的实测也落在约 30 万到 200 万次查询的量级。

区间法真正的成本优势也正在于此。它不仅累积历史约束，还用当前区间动态指导下一步查询位置。批处理格方法改写了约束的代数表示，但如果前端依然靠随机采样攒乘子，就不会自动继承这部分定向搜索红利。

## 把成功查询留下来：共享未知数的模方程

换一种视角。把收集到的一批正响应乘子 \(s_1,\ldots,s_n\) 写在一起，每个样本都满足

$$
\boxed{m_0s_i-q_iN=2B+\varepsilon_i,\qquad 0\le\varepsilon_i\lt B.}
$$

这里 \(m_0\) 为全部方程共享的未知数，\(q_i=\lfloor m_0s_i/N\rfloor\) 是各样本独有的未知商，\(\varepsilon_i\) 是窄窗口内的残差。真正携带信息的是界约束 \(0\le\varepsilon_i\lt B\)，去掉它就只剩平凡的模运算恒等式。

取窗口中心 \(h=5B/2\)，定义中心化误差

$$
\nu_i=m_0s_i-q_iN-h=\varepsilon_i-\frac B2,
\qquad -\frac B2\le\nu_i\lt \frac B2.
$$

中心化将单坐标的最坏误差从 \(B\) 减半到 \(B/2\)，已知中心 \(h\) 随后充当 CVP 的目标坐标。这组方程呈现出 [Boneh–Venkatesan 提出的 Hidden Number Problem](https://crypto.stanford.edu/~dabo/abstracts/dhmsb.html)（HNP）的典型形状，即已知乘子以及同一未知数倍数的有界误差近似，各项对应关系如下：

| HNP 类对象 | 本例 |
|---|---|
| 共享未知数 | \(m_0\) |
| 已知乘子 | 正响应对应的 \(s_i\) |
| 已知近似值 | 每个样本都相同的 \(h\) |
| 模数与误差 | \(N\)；\(|\nu_i|\le B/2\) |

不过这与标准随机 HNP 仍有几点差异。此处模数 \(N\) 是合数，乘子 \(s_i\) 经过接受条件筛选，近似值恒定为 \(h\)，而且攻击者可以自适应选取乘子，因此不能直接套用标准 HNP 的恢复定理。

### “大约需要 L/16 个样本”从哪里来

对任意可逆乘子 \(s_i\)，集合

$$
\mathcal W_i=\{x\in\mathbb Z_N:xs_i\bmod N\in\mathcal P\}
$$

精确包含 \(B\) 个整数（乘以 \(s_i\) 是 \(\mathbb Z_N\) 上的置换）。但单个集合的大小决定不了交集大小，比如重复使用同一个乘子就完全不会削减候选。

如果引入随机覆盖启发式，假设不同乘子的约束对错误候选近似独立，那么残存错误候选数的尺度为

$$
C\rho^n,
$$

其中 \(C\) 是初始候选规模（未知目标可粗取 \(C\approx N\)，已知目标前缀正确则取 \(C\approx B\)）。令该期望远小于 1，得到

$$
n\gtrsim\frac{\log_2 C}{w},\qquad w=\log_2(N/B).
$$

名义代入 \(\log_2N\approx L\)、\(w\approx16\)，便出现常见的 \(n\sim L/16\)（利用前缀先验约少一个样本）。这一估算把单集合精确计数外推到了多集合随机交集，只给出了样本数的信息论尺度，并不涉及格算法能否实际解出目标，后者需要回到格几何里单独分析。

## 逐坐标构造精确的 CVP

[Nguyen 的 Public-Key Cryptanalysis](https://www.di.ens.fr/~pnguyen/PubSantanderNotes.pdf) §7.2 给出了 Bleichenbacher 攻击的格解释。下面沿用其构造思路，但保留精确比例 \(\rho=B/N\)，不把 \(B\approx N/65536\) 当成等式。全文固定采用**行格基**约定，即格点由整数行向量右乘基矩阵得到。为将全部模方程拼入同一张格基，令

$$
E=\begin{pmatrix}
\rho&s_1&s_2&\cdots&s_n\\
0&N&0&\cdots&0\\
0&0&N&\cdots&0\\
\vdots&\vdots&&\ddots&\vdots\\
0&0&0&\cdots&N
\end{pmatrix},\qquad \Lambda=\{zE:z\in\mathbb Z^{n+1}\}.
$$

首行把共享系数同时送入全部样本坐标，其余对角行让每个样本独立消去对应倍数的 \(N\)。因此

$$
\begin{aligned}
v&=(m_0,-q_1,\ldots,-q_n)E\\
 &=(\rho m_0,m_0s_1-q_1N,\ldots,m_0s_n-q_nN)\\
 &=(\rho m_0,2B+\varepsilon_1,\ldots,2B+\varepsilon_n)\in\Lambda.
\end{aligned}
$$

由于基矩阵对角元取了 \(+N\)，商对应的整数系数必须是 \(-q_i\)，手算或编码时切勿写成 \(+q_i\)。

### 为什么第一个坐标要用 B/N

后 \(n\) 个坐标已经由 oracle 限定在宽度 \(B\) 的窗口里。首坐标需要携带 \(m_0\)，又不能让它 \(N\) 量级的取值盖过其余坐标的误差。取缩放因子 \(\rho=B/N\)，恰有

$$
0\le\rho m_0\lt B.
$$

配合已知目标向量

$$
t=\left(\frac B2,h,\ldots,h\right),
$$

误差向量与距离上界随即给出

$$
\begin{aligned}
v-t&=\left(\rho m_0-\frac B2,\nu_1,\ldots,\nu_n\right),\\
\|v-t\|_2^2&=\left(\rho m_0-\frac B2\right)^2+\sum_{i=1}^n\nu_i^2\\
 &\le\frac{(n+1)B^2}{4}.
\end{aligned}
$$

问题由此化归为维度 \(D=n+1\) 的 closest vector problem，即寻找最接近 \(t\) 的格点并期待命中 \(v\)。为与一般 HNP 构造保持一致，首坐标这里只用了 \(m_0\in[0,N)\) 的粗先验，已知 \(m_0\in[2B,3B)\) 时还可以进一步收紧首坐标设置。

沿首列展开，格行列式直接给出

$$
\boxed{\det\Lambda=\rho N^n=BN^{n-1}.}
$$

文献中常见的 \(N^n/65536\) 则是将 \(\rho\) 固定为 \(2^{-16}\) 的近似缩放版本，对应的格与上式略有出入。

### 一个能逐项检查的代数例

取小参数 \(N=101\)、\(B=4\)、\(m_0=9\) 构造一个可直接手算核对的代数例。选 \((s_1,s_2,s_3)=(57,46,91)\)，乘积展开为

$$
9\cdot57=5\cdot101+8,\qquad
9\cdot46=4\cdot101+10,\qquad
9\cdot91=8\cdot101+11.
$$

三个余数全落在 \([8,12)\)，对应 \(q=(5,4,8)\)、\(\varepsilon=(0,2,3)\)，于是

$$
\begin{aligned}
(9,-5,-4,-8)E&=\left(\frac{36}{101},8,10,11\right),\\
t&=(2,10,10,10),\\
v-t&=\left(-\frac{166}{101},-2,0,1\right),\\
\|v-t\|_2^2&=\frac{166^2}{101^2}+4+0+1\\
 &=\frac{78561}{10201}\approx7.7013.
\end{aligned}
$$

最坏范数平方界为 \(B^2D/4=16\)，实际值显著更小，格行列式为 \(4\cdot101^2=40804\)。这里还可以直接穷举 0 到 100 核对三条约束确实唯一锁定了 9：

```python
N, B = 101, 4
ss = [57, 46, 91]
survivors = [
    x for x in range(N)
    if all(2 * B <= x * s % N < 3 * B for s in ss)
]
assert survivors == [9]
```

求得格点 \(v\) 后，从首坐标 \(v_0=36/101\) 即可读出 \(m_0=v_0/\rho=9\)。

### 清分母要同时缩放基和目标

整数格约简器无法直接读入分数 \(B/N\)，最干脆的精确清分母方式是将基矩阵与目标向量整体同乘 \(N\)：

$$
\widehat E=NE,\qquad\widehat t=Nt,\qquad\widehat v=Nv.
$$

整体相似缩放会把所有欧氏距离同乘 \(N\)、\(D\) 维行列式同乘 \(N^D\)，保持最近点几何不变（若只放大某一列则会扭曲欧氏度量）。对应的整数构造可直接写作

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

缩放后首坐标变为 \(\widehat v_0=Bm_0\)，候选向量首坐标必须能被 \(B\) 整除才能读出整数明文。由于整体多乘了一个 \(N\)，这里的矩阵元素比固定 \(2^{17}\) 缩放的演示版本更大，相同维度下的约简耗时也会随之增加。

## Embedding 多了一个维度，也多了候选陷阱

上面构造的是 CVP，格点 \(v\) 只是靠近目标 \(t\)，本身并不特别短。若想让约简器直接把目标误差当成短向量暴露出来，可以引入正参数 \(\tau\) 做 Kannan embedding（对照 [Surin–Cohney 的教程](https://eprint.iacr.org/2023/032)），构造

$$
E_{\mathrm{emb}}=
\begin{pmatrix}
E&0\\
t&\tau
\end{pmatrix}.
$$

新格维度增至 \(n+2\)，行列式为

$$
\det\Lambda_{\mathrm{emb}}=\tau\det\Lambda=\tau BN^{n-1}.
$$

取整数系数 \((m_0,-q_1,\ldots,-q_n,-1)\) 左乘基矩阵，即得包含误差的格向量

$$
u_{\mathrm{emb}}=(v-t,-\tau),\qquad
\|u_{\mathrm{emb}}\|_2^2=\|v-t\|_2^2+\tau^2.
$$

这里藏着一个很容易踩的坑。若取 \(\tau=B\)，行列式为 \(B^2N^{n-1}\)，但原格中原本就躺着向量

$$
(N,-s_1,\ldots,-s_n)E=(B,0,\ldots,0),
$$

它在 embedding 格里对应无信息短向量 \((B,0,\ldots,0,0)\)，长度恰为 \(B\)。而目标向量 \(u_{\mathrm{emb}}\) 的长度至少为 \(B\)，只要误差非零就严格更长。**在这一参数下，即使拥有精确的 SVP oracle，返回的最短向量也不是明文。**

实际运行中目标向量有时会出现在约简基的第二行，但位置并没有保证。写求解代码时不能偷懒硬读 `basis[1]`，而应遍历约简基候选、搜索短向量组合，或调整 embedding 参数与缩放表示。

### 按构造读坐标，再用 RSA 检查

若候选向量 \(z\) 的末坐标为 \(-\tau\)，即可按 \((v-t,-\tau)\) 解读（若末坐标为 \(+\tau\)，先取 \(-z\)）。归一化后还原

$$
\widetilde m_0=\frac1\rho\left(z_0+\frac B2\right).
$$

注意这里加回了目标首坐标 \(B/2\)，因为 \(z_0\) 是误差坐标，而 CVP 输出的 \(v_0\) 是格点坐标，两者不能混用。

无论走 CVP 还是 embedding，筛选出的候选都必须通过 RSA 校验

$$
\widetilde m_0\in\mathbb Z\cap[0,N),\qquad
\widetilde m_0^{\,e}\bmod N=c_0.
$$

仅满足采样不等式、末坐标为 \(\pm\tau\) 或向量够短都只是筛选条件。只有通过再加密检验，才执行去盲化 \(m=\widetilde m_0s_0^{-1}\bmod N\) 并复核 \(m^e\bmod N=c\)。

## 样本够多，为什么还不一定恢复

样本计数给出的是信息论尺度，格行列式给出的是几何体积尺度。要判断攻击能否真正落地，还要回答两个问题，即目标格点是否为唯一最近点，以及具体算法能不能把它找出来。

### 行列式能给出的几何尺度

对 \(D\) 维格，Gaussian heuristic（GH）以体积等于基本胞腔的球半径作为典型短向量尺度

$$
\mathrm{GH}(\Lambda)=
\frac{\Gamma(D/2+1)^{1/D}}{\sqrt\pi}(\det\Lambda)^{1/D}
\sim\sqrt{\frac{D}{2\pi e}}(\det\Lambda)^{1/D}.
$$

在一般格中常拿它估算竞争格点的尺度，但前面已经显式构造了非零格向量 \((B,0,\ldots,0)\)，因此精确地有 \(\lambda_1(\Lambda)\le B\)。一旦 GH 大于 \(B\)，它就会系统性高估最短向量长度，不能直接当成这个特殊格的 \(\lambda_1\) 预测。

令 \(\ell=\log_2N\)（与整数位长 \(L\) 区分），\(\Delta=(\det\Lambda)^{1/D}\)。由 \(D=n+1\) 和 \(\rho=2^{-w}\) 得

$$
\log_2\Delta=\frac{n\ell-w}{D}=\ell-\frac{\ell+w}{D}.
$$

再令 \(\gamma=\tfrac12\log_2(2\pi e)\approx2.0471\)。将渐近 GH 与最坏目标距离 \(B\sqrt D/2\) 相比，有

$$
\log_2\frac{\mathrm{GH}}{B\sqrt D/2}
\approx w+1-\gamma-\frac{\ell+w}{D}.
$$

要求目标距离小于 GH（且分母为正），便得到维度尺度

$$
D\gtrsim\frac{\ell+w}{w+1-\gamma}.
$$

如果把球体积常数也略去、直接拿 \(\sqrt D\,\Delta\) 比较，就退化为粗估 \(D\gtrsim(\ell+w)/(w+1)\)。再忽略分子中的 \(w\) 并名义取 \(w\approx16\)，文献里常见的 \(D\gg L/17\) 就出现了。这些化简说明了经验常数的来历，其中 \(\gg\) 本身就留有算法余量，不宜读成精确的临界维度。

### 唯一最近点的充分条件

设 \(R=\|t-v\|_2\)，\(\lambda_1(\Lambda)\) 为最短非零格向量长度。若

$$
R\lt \frac{\lambda_1(\Lambda)}2,
$$

则 \(v\) 必为唯一最近点。这只需三角不等式即可证明，对任意其他格点 \(v'\) 均有

$$
\|t-v'\|_2\ge\|v-v'\|_2-\|t-v\|_2
\ge\lambda_1-R\gt R.
$$

将 \(\lambda_1\) 替换为 GH，便得到启发式诊断条件 \(R\lt \mathrm{GH}/2\)。代入最坏距离，对应的维度尺度为

$$
D\gtrsim\frac{\ell+w}{w-\gamma}.
$$

取名义参数 \(\ell=L\)、\(w=16\) 代入上面三种比较尺度，得到对应的**实数维度尺度 \(D\)**（样本数为 \(n=D-1\)）：

| 比较方式 | \(L=512\) | \(L=1024\) | 性质 |
|---|---|---|---|
| \(R\) 对 \(\sqrt D\Delta\) | 31.06 | 61.18 | 粗几何估计 |
| \(R\) 对 GH | 35.31 | 69.55 | 含球体积常数的启发式 |
| \(R\) 对 GH/2 | 37.84 | 74.54 | 启发式替换唯一性充分条件 |

约 61、70、75 的差异主要取决于保留了哪些几何常数，接近某次实验样本数并不说明对应常数就是算法阈值。同时因为 \(\lambda_1(\Lambda)\le B\)，把最坏距离 \(B\sqrt D/2\) 代入真实的 \(\lambda_1/2\) 条件无法构成恢复证明，表中的 \(\mathrm{GH}/2\) 仍属于体积尺度对照。另外，\(R=\|t-v\|_2\) 依赖不可见的真格点 \(v\)。在已知明文的实验里可以用来做诊断，但在真实攻击中通过再加密校验之前，候选点到 \(t\) 的距离本身无法证明它就是真解。

### nearest plane 还要看误差方向

LLL 或 BKZ 产出约简基后，Babai nearest plane 在该基上求近似 CVP 解。设基为 \(b_1,\ldots,b_D\)，Gram–Schmidt 正交化为 \(b_1^*,\ldots,b_D^*\)，真误差为 \(e_t=t-v\)。能够精确恢复 \(v\) 的充分条件是

$$
\left|\frac{\langle e_t,b_i^*\rangle}{\|b_i^*\|_2^2}\right|\lt \frac12,
\qquad i=1,\ldots,D.
$$

沿 Babai 逆序消去的步骤归纳即可证明。只要更高层的整数系数已经正确减去，剩余格点沿 \(b_i^*\) 的坐标必为整数，上述投影误差小于半格，舍入便精确命中该整数。由此立得更保守的球形充分条件

$$
\|e_t\|_2\lt \frac12\min_i\|b_i^*\|_2.
$$

这里卡住恢复的是**最小 GS 长度**与误差方向，与最短向量唯一性或行列式不是同一回事。同样，LLL 关于首向量的经典最坏界（例如常用参数下的 \(\|b_1\|\le2^{(D-1)/2}\lambda_1\)）以及约简分析里的 root-Hermite factor，都不能直接换算成 Babai 求解当前目标的保证。

## Babai 要看什么：GS 范数与 Seysen 的边界

既然最后一步由 Babai 完成，很自然会追问，能否通过构造“更均衡的约简基”压低恢复所需的样本数？回答之前，得先把两条不同的界分开。

### 输出距离的界，不等于恢复真值的界

对任意目标 \(t\)，Babai 输出 \(v_{\mathrm B}\) 的残差可在 GS 正交基上展开为

$$
t-v_{\mathrm B}=\sum_{i=1}^D\theta_i b_i^*,\qquad |\theta_i|\le\frac12.
$$

由正交性即得**输出距离**上界

$$
\boxed{\|t-v_{\mathrm B}\|_2\le
\frac12\sqrt{\sum_{i=1}^D\|b_i^*\|_2^2}.}
$$

它约束的是输出点离目标有多近，而非输出点是否等于真格点 \(v\)，与上一节的投影条件不能互换。

由于 GS 长度的乘积等于行列式，AM–GM 不等式给出

$$
\begin{aligned}
\prod_{i=1}^D\|b_i^*\|_2&=\det\Lambda,\\
\sum_{i=1}^D\|b_i^*\|_2^2&\ge D(\det\Lambda)^{2/D}=D\Delta^2.
\end{aligned}
$$

等号仅在全部 GS 长度相等时成立，此时该上界表达式取到下限 \(\sqrt D\Delta/2\)（这是上界公式本身的最小值，并非算法误差的下界，也不保证给定格存在能取等号的整数基）。它与渐近 GH 的比值为

$$
\frac{\sqrt D\Delta/2}{\sqrt{D/(2\pi e)}\Delta}=\frac{\sqrt{2\pi e}}2\approx2.066.
$$

即便约简基的 GS 长度分布已经很平坦，这个最坏输出上界依然推不出命中真格点。实测约简基对 Babai 的效果时，至少要直接观察 \(\sum_i\|b_i^*\|^2\) 与 \(\min_i\|b_i^*\|\)，并在可控实验中对照真误差投影与最终再加密结果。

### Seysen 指标约束的是非正交性

令对偶基 \(b_i^\vee\) 满足 \(\langle b_i,b_j^\vee\rangle=\delta_{ij}\)，Seysen 定义的目标量为

$$
S(E)=\sum_{i=1}^D\|b_i\|_2^2\|b_i^\vee\|_2^2\ge D,
$$

下界由 Cauchy–Schwarz 给出，等号当且仅当基正交时取得。对原基做整数初等变换

$$
b_i' =b_i+a b_j\quad(i\ne j,\ a\in\mathbb Z)
$$

时，对偶基随之更新为

$$
(b_j^\vee)'=b_j^\vee-a b_i^\vee,
$$

其余原基与对偶基向量保持不变。直接展开交叉内积可知

$$
\langle b_i+a b_j,b_j^\vee-a b_i^\vee\rangle=0-a+a-0=0,
$$

其余配对也依然满足 Kronecker delta。经典 size reduction 利用这类变换压低局部 GS 系数，Seysen reduction 则按原基与对偶基的联合目标挑选变换。

但 \(S(E)\) 很小并不意味着 GS 长度均衡。看一个简单的反例：

$$
E=\begin{pmatrix}1&0\\0&100\end{pmatrix},\qquad
E^\vee=\begin{pmatrix}1&0\\0&1/100\end{pmatrix}.
$$

这组基完全正交，而且

$$
S(E)=1^2\cdot1^2+100^2\cdot(1/100)^2=2
$$

已经触及理论最小值，但两个 GS 长度分别是 1 和 100，相差两个数量级，范数平方和高达 10001，而行列式给出的 AM–GM 下限只有 200。

更一般地，对任意基向量做缩放 \(b_i\mapsto a_i b_i\) 时，对偶向量同步缩放为 \(b_i^\vee\mapsto b_i^\vee/a_i\)，乘积项保持不变（这一缩放用来观察指标性质，不保持原格）。可见 \(S(E)\) 衡量的是非正交程度，并不直接约束向量长度的均衡性。指望靠 Seysen 压低 \(S(E)\) 来自动拉平 GS 分布并减少 Babai 所需样本，在理论上并不成立，只能作为实验假设逐项检验。

## 把预测放回实验

下面对照三组参数规模与实现各异的实验数据，包括 Nguyen 讲义里的经典 NTL 结果、用 `bleichenbacher_lattice_demo.py` 跑出的小模数 RSA 演示，以及先前用 `blaster_vs_fplll.py` 测得的 fplll 与 BLASter 对比。

### 40/80 是历史实验数

Nguyen 讲义 §7.2（印刷页 40）记录了使用 NTL 做 LLL 与 blocksize 10/20 的 BKZ 约简后再调用 Babai 的典型量级：

| 模数位数 | 正响应样本量级 | CVP 维度量级 | 按每样本 65536 次摊算的查询量 | 文献中的运行时间量级 |
|---|---|---|---|---|
| 512 | 40 | 41 | 2,621,440 | 数秒 |
| 1024 | 80 | 81 | 5,242,880 | 数分钟 |

表中查询量按名义前缀接受率 \(2^{-16}\) 估算，真实 \(N/B\) 和完整格式比例都会拉高采样成本。在这两组规模下，批处理格方法并没有减少查询总数，因为原始算法进入单区间阶段后可以定向选乘子，而简单随机采样建格仍要支付碰撞开销。不过也不能由此推出格方法的查询数必然比原始攻击差 \(\Theta(k)\) 倍，原始算法在单区间阶段同样需要随模数长度增长的多轮收缩。

### 教学模型实际检查了什么

`bleichenbacher_lattice_demo.py` 使用固定种子 `0xC0FFEE` 生成 128/192/256 位的小 RSA 模数，目标是已编码的合法明文。脚本采用 prefix oracle 并跳过初始盲化，调用 fplll 做 LLL 后用精确有理数 GS 与 Babai 求候选，最后检查 RSA 再加密关系。模拟服务端直接以 \(ms\bmod N\) 计算响应以省去每次私钥幂运算，攻击端仍只读取 1 bit 结果（乘子 \(s\) 本身是攻击者选定的公开量），数学响应与真实解密端完全一致。

在 macOS arm64、Python 3.14.3、fplll 5.5.0 环境下运行该脚本，三组固定实例的首次验证通过记录如下：

| 位数 | \(k\) | 首次验证通过的 \(n\) | 维度 | \(w=\log_2(N/B)\) | 样本池大小 | 采完整个池的实际查询数 |
|---|---|---|---|---|---|---|
| 128 | 16 | 9 | 10 | 15.32 | 22 | 847,638 |
| 192 | 24 | 14 | 15 | 15.15 | 26 | 942,188 |
| 256 | 32 | 17 | 18 | 15.81 | 30 | 1,703,160 |

程序先采完整个样本池，再依次截取前 \(n\) 个乘子扫描样本数，因此输出的

```text
128 bit: n=9,  queries=346761, RECOVERED m
192 bit: n=14, queries=507332, RECOVERED m
256 bit: n=17, queries=965124, RECOVERED m
```

中，`queries` 实际是按 \(\lfloor Q_{\mathrm{pool}}n/n_{\mathrm{pool}}\rfloor\) 摊算的（例如 \(847638\cdot9/22=346761\)），并不是收集到第 9 次正响应时的实际停止计数，整次采样的真实开销见上表最后一列。

另外，脚本构造的整数格采用固定 \(2^{-16}\) 缩放，定义为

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

候选首坐标是 \(2m\)，代码按 `vec[0] // 2` 恢复明文。这与前文的精确 \(B/N\) 缩放不同，首坐标误差为 \(m/2^{16}-N/2^{17}\)，误差界应按实际 \(N\) 估算，不能直接套用 \(B\sqrt D/2\)。

脚本还均匀抽取 20 万个前缀正确的整数，实测了完整格式通过率：

| \(k\) | 通过数 / 200,000 | 观测比例 | 精确计数预测 \(\eta_k\) |
|---|---|---|---|
| 16 | 4,443 | 0.022215 | 0.022494 |
| 24 | 10,359 | 0.051795 | 0.051677 |
| 32 | 15,958 | 0.079790 | 0.079960 |

实测比例与有限长度公式吻合。在均匀采样模型下，换成完整格式 oracle 收集同数量正响应的期望成本倍率分别为 44.46、19.35 与 12.51（不过换成完整格式 oracle 后，条件分布变化是否影响同一 \(n\) 下的恢复率还需单独测试）。这里的 9/14/17 也只是单次固定实例样本池中的首次成功位置，如果要测定稳定的恢复阈值或跨实例成功率，需要对大量独立实例记录真实的停止查询数与每个 \(n\) 的成功率。

在安装好 Python 且 `fplll` 位于 `PATH` 的环境中，可直接复现三组运行：

```bash
python3 -I bleichenbacher_lattice_demo.py 128
python3 -I bleichenbacher_lattice_demo.py 192
python3 -I bleichenbacher_lattice_demo.py 256
```

### Seysen 比较实验的负结果能解释到哪里

下面保留先前用 `blaster_vs_fplll.py` 测得的 fplll 与 BLASter 对比数据（未在当前环境中重跑）。

测试所用的 BLASter 实现受 `int64` 存储限制，无法直接读入上述教学格中约 145/209/273 bit 的大整数元素，且其使用 `float64` SVD 检查秩时，会把满秩的大整数基误判为秩不足。对这类下三角结构的整数基，非零对角元本身就已经保证满秩，一般整数基也可通过模素数消元核验满秩（直接把浮点判秩改成恒返回满秩只适用于已知满秩的受控输入）。

为了让矩阵元素装进 `int64`，`blaster_vs_fplll.py` 改用 59 位参数与 2 bit 名义窗口，具体取 \(B=2^{57}\)，在 \((3B,2^{59})\) 中选取奇数 \(N\)，隐藏值取自 \([2B,3B)\)。它没有生成 RSA 模数，也不要求 \(N\) 为素数，属于一组替代 HNP（surrogate HNP）实验，与完整 RSA 实例并不等价。

每个样本数各测 6 个实例，恢复结果如下：

| \(n\) | fplll LLL | fplll BKZ-20 | BLASter size reduction | BLASter Seysen | BLASter Seysen + BKZ-20 |
|---|---|---|---|---|---|
| 80 | 0/6 | 2/6 | 0/6 | 0/6 | 0/6 |
| 96 | 0/6 | 0/6 | 0/6 | 0/6 | 0/6 |
| 112 | 0/6 | 1/6 | 0/6 | 0/6 | 0/6 |
| 128 | 0/6 | 1/6 | 0/6 | 0/6 | 0/6 |
| 144 | 0/6 | 1/6 | 0/6 | 0/6 | 0/6 |

在 \(n=112\) 的前四个实例上，各方法约简后的

$$
\log_2\sqrt{\sum_i\|b_i^*\|_2^2}
$$

均值分别为 fplll LLL 64.91、fplll BKZ-20 64.87、BLASter size reduction 66.49、BLASter Seysen 66.56、BLASter Seysen + BKZ-20 66.60。该值越大，前文的 Babai 输出距离上界越松，BLASter 三组在这里高出约 1.6 bit，对应约三倍的界差距。

这组结果没有支持“打开 Seysen 就能降低样本阈值”，但考虑到每组仅有 6 个样本、整体成功率偏低，加上测试实现的 `float64`/`int64` 数值限制（脚本中的 `float64` 转整型探针也指向精度损耗），它同样不足以证伪精确算术下的 Seysen 约简。更直接的排查方式，是在同一个核对无误的大整数格上同步记录约简前后的 \(S(E)\)、\(\sum_i\|b_i^*\|^2\)、\(\min_i\|b_i^*\|\)、真误差投影与最终再加密成功率，看看中间指标的变化究竟有没有传导到恢复率上。

## 这个模型能迁移到哪里

可以把整条推导压缩成三步：

$$
\begin{aligned}
\text{正响应}&\Longrightarrow 2B\le m_0s_i\bmod N\lt 3B\\
&\Longrightarrow m_0s_i-q_iN=h+\nu_i,\quad |\nu_i|\le B/2\\
&\Longrightarrow v\in\Lambda,\quad \|v-t\|\le B\sqrt{n+1}/2.
\end{aligned}
$$

前两步由编码与模运算确定，第三步将其落为显式格构造，至于最近点是否唯一以及 Babai 能否命中则需另行检验。真正能跨问题迁移的，正是这种“共享未知系数加有界误差”的方程形态。

以 ECDSA 为例，签名方程满足 \(s_i^{\mathrm{sig}}k_i\equiv h_i+r_i d\pmod q\)。一旦 nonce \(k_i\) 存在可用近似，改写为

$$
k_i\equiv (s_i^{\mathrm{sig}})^{-1}h_i+(s_i^{\mathrm{sig}})^{-1}r_i d\pmod q,
$$

就能围绕共享私钥 \(d\) 建立同构约束。此时已知乘子是 \((s_i^{\mathrm{sig}})^{-1}r_i\)（切勿把消息项 \(r_i^{-1}h_i\) 误当成私钥乘子），具体格基再随泄漏模型调整。

相比之下，Coppersmith 面向的是模方程小根 \(f(x)\equiv0\pmod N\)，用多项式移位与幂次构造格，再从约简出的短多项式求根。这里则把未知明文和商放进格点系数，把截断误差转化成到目标向量的距离，两者适用条件并不互通。

[Manger 对 RSA-OAEP 的攻击](https://www.iacr.org/archive/crypto2001/21390229.pdf)采用的是另一种 oracle 结构，服务端判断解密整数是否越过阈值 \(2^{8(k-1)}\)。它的查询方式属于自适应区间逼近而非窄窗口碰撞，无论查询复杂度还是搜索机制都与 Bleichenbacher 攻击不同，也不能简单等同于原明文上的普通二分查找。

### 并行样本需要什么共同对象

[The 9 Lives of Bleichenbacher's CAT](https://yuval.yarom.org/pdfs/RonenGGSWY19.pdf)（2019，Ronen、Gillham、Genkin、Shamir、Wong、Yarom）在 §VII 中讨论了同一 RSA 密钥下的并行查询，做法是先并行执行部分自适应搜索，再用格合并各路信息，并非彻底放弃自适应采样。

只要多个 oracle 共享同一个模数 \(N\) 和目标明文，正响应就能汇入关于同一个 \(m_0\) 的方程组。无关密钥之间没有共同未知数，自然无法拼进同一张格基。至于带噪 oracle，错误约束会直接破坏目标格点，也不是单纯多加几行样本就能消化的。

### 真正需要关闭的是可区分的解密行为

[RFC 8017 §7.2.2](https://datatracker.ietf.org/doc/html/rfc8017#section-7.2.2) 要求实现杜绝一切可区分的解密失败行为，包括报错信息与耗时。只统一一段错误文本往往不够，只要后续协议流程仍对格式是否有效表现出差异，判定谓词就依然存在。反过来看，改动填充前缀、挪动窗口中心或让近似中心随查询变化，也不会自动消除 HNP 的代数结构。

回看全篇，PKCS#1 v1.5 编码把明文倍数压进窄窗口，RSA 乘法结构将窗口变成有界模方程，格表示把共享未知数收拢到同一个几何对象里。自适应区间法依靠定向选乘子压低碰撞开销，批处理建格让多路约束更易组合，而行列式只给参数尺度，攻击能否落地最终仍由约简基的 Babai 条件与 RSA 再加密校验决定。

## 参考资料

- [RFC 8017：PKCS #1 v2.2](https://datatracker.ietf.org/doc/html/rfc8017)，§7.2.1 编码，§7.2.2 解码与不可区分的失败行为。
- [Bleichenbacher（1998）：Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://yurichev.org/Bleich1/bleichenbacher98.pdf)，§3 的原始算法及成本分析，§6 的实验。
- [Nguyen（2008 讲义 / 2009 出版）：Public-Key Cryptanalysis](https://www.di.ens.fr/~pnguyen/PubSantanderNotes.pdf)，§7.2，印刷页 37–40。不同版本宜按标题和公式定位。
- [Surin、Cohney：A Gentle Tutorial for Lattice-Based Cryptanalysis，ePrint 2023/032](https://eprint.iacr.org/2023/032)，HNP 与 embedding 的对照阅读。
- [Boneh、Venkatesan（1996）：Hardness of Computing the Most Significant Bits of Secret Keys in Diffie-Hellman and Related Schemes](https://crypto.stanford.edu/~dabo/abstracts/dhmsb.html)，HNP 的来源。
- [Manger（2001）：A Chosen Ciphertext Attack on RSA-OAEP](https://www.iacr.org/archive/crypto2001/21390229.pdf)，阈值 oracle 的对照。
- [Seysen（1993）：Simultaneous Reduction of a Lattice Basis and its Reciprocal Basis](https://doi.org/10.1007/BF01202355)。
- [Ducas、Pulles、Stevens：Towards a Modern LLL Implementation，ePrint 2025/774](https://eprint.iacr.org/2025/774) 与 [BLASter 源码](https://github.com/ludopulles/BLASter)，前文 BLASter 实现对比的参考依据。
- [Ronen 等（2019）：The 9 Lives of Bleichenbacher's CAT](https://yuval.yarom.org/pdfs/RonenGGSWY19.pdf)，§VII 的同密钥并行攻击。

