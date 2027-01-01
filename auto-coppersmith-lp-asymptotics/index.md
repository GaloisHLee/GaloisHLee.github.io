# Automated Coppersmith 的渐近界：线性规划对偶与一个精确 SageMath 实现


> Reading: Ding et al., ePrint 2026/1027。本文拆解两个问题：Automated Coppersmith 的 shift 选择为何在缩放后退化为线性规划，以及 Theorem 4 的渐近系数如何写成 \(P\) 上的积分。[^paper]

推导主链是 shift 可行性 → 逐点 ILP → 缩放 LP → 对偶分片 → Ehrhart 积分。实现部分核对 `auto-copper` 用精确有理数算对偶顶点、满维单元格与积分的过程，并用有限参数例子验证 Algorithm 2。

<!--more-->

## 问题设定与 notation

论文是 Zhaopeng Ding、Zhaopeng Dai、Baofeng Wu、Yanshuo Zhang、Kejun Zhang 的 *Computing Asymptotic Bounds for the Automated Coppersmith Method via Linear Programming*。[^paper] `auto-copper` 是对应的 SageMath 10.6 实现。下文的数学链取自论文，实现细节取自仓库源码，实验数字来自本机运行。

考虑同余系统

\[
f_j(x_1,\dots,x_k)\equiv 0 \pmod{M^{e_j}},\qquad 1\le j\le n, \tag{3}
\]

其中每个 \(f_j\in\mathbb{Z}[x_1,\dots,x_k]\) 是非零、非平凡、首一（monic）的多项式，且常数单项式在支撑里，即 \(0\in A(f_j)\)。\(A(f_j)\) 表示非零系数对应的指数集。设

\[
\operatorname{LM}(f_j)=x^{\alpha_j}
\]

为按固定单项式序取的首项单项式，\(\mathbf{e}=(e_1,\dots,e_n)\in\mathbb{Z}_{>0}^n\) 是模数指数向量。目标是恢复共同小根 \(x^{(0)}\)，满足 \(|x_i^{(0)}|\lt X_i\)，其中 \(X_i\) 是预先给定的正界。

Automated Coppersmith 的输入里还有一个有限单项式集 \(M_m\)。在渐近层，论文取

\[
M_m = \left\{x^\beta \mid \beta\in mP\cap\mathbb{Z}^k\right\},
\]

其中 \(P\subseteq\mathbb{R}_{\ge 0}^k\) 是满维有理多胞体。目标是求 \(m\to\infty\) 时可由该构造恢复的参数区域，即形如

\[
\prod_{j=1}^{k} X_j^{\sigma_j} \lt M^{\sigma_0-\varepsilon}
\]

的渐近界。

### 边界：从 equation (3) 起步

论文和仓库都从 equation (3) 切入。上游如何把 CIHNP、MIHNP 或 ECHNP 的协议关系消元成 \(f_j(x)\equiv 0\pmod{M^{e_j}}\)，以及下游如何用 Gröbner basis、resultant 或 variety 从辅助多项式恢复根，都在自动化范围之外。这里的自动化只接管中段：在同余系统、单项式序和单项式区域 \(P\) 给定之后，自动选择 shift 并精确计算 \(m\to\infty\) 时的渐近行列式指数。

后文出现“可恢复”时需区分两层含义。Theorem 4 与 Algorithm 1 依赖 cancellation-free 假设，只读取多项式支撑、首项单项式和模幂指数，给出的是**固定 \(P\) 与项序**下的渐近行列式界，既不包含对所有有理多胞体的全局优化，也不构成端到端攻击保证。实际有限维恢复仍受 Algorithm 2 的真实多项式系数、有限维格规约常数以及 Assumption 1 约束。

## 从原论文到通用骨架

### 一元情形完整推导

设 \(f(x)\in\mathbb{Z}[x]\) monic、\(\deg f=\delta\)，目标是在模 \(N\) 下找小根 \(x_0\)，\(|x_0|\lt X\)。原论文（以及 Howgrave–Graham 的重述）用的 shift 族是

\[
g_{i,j}(x)=x^i f(x)^j N^{t-j},\qquad 0\le i\lt\delta,\quad 0\le j\lt t.
\]

每个 \(g_{i,j}\) 在 \(x_0\) 处模 \(N^t\) 为零，其中 \(f(x_0)^j\) 贡献 \(N^j\)，\(N^{t-j}\) 补足到 \(N^t\)。单项式集为 \(\{1,x,\dots,x^{\delta t-1}\}\)，共 \(n=\delta t\) 个。按升序排列后基矩阵呈三角状，因为 \(g_{i,j}\) 的首项 \(x^{i+\delta j}\) 恰好覆盖全部指数各一次。

行列式可以直接写出。\(N\) 的总指数是 \(\sum_{j=0}^{t-1}(t-j)\delta=\delta t(t+1)/2\)，\(X\) 的总指数是

\[
\begin{aligned}
\sum_{j=0}^{t-1}\sum_{i=0}^{\delta-1}(i+\delta j)
&=\frac{\delta t(\delta t-1)}{2},
\end{aligned}
\]

所以

\[
\det(L)=N^{\delta t(t+1)/2}X^{\delta t(\delta t-1)/2}.
\]

LLL 给出第一短向量 \(\|b_1\|\le2^{(n-1)/4}\det^{1/n}\)，Howgrave–Graham 要求 \(\|b_1\|\lt N^t/\sqrt{n}\)。合并后两边取 \(n\) 次方，将常数因子收进 \(N^{-\varepsilon}\)，得到

\[
X^{\delta t(\delta t-1)/2}\lt N^{\delta t(t-1)/2}
\quad\Longrightarrow\quad
X\lt N^{(t-1)/(\delta t-1)}\to N^{1/\delta}.
\]

渐近界即为 \(X\lt N^{1/\delta-\varepsilon}\)。若只知 \(f(x)\equiv0\pmod b\) 且 \(b\mid N,\ b\ge N^\beta\)，经典结果将界改为 \(X\lt N^{\beta^2/\delta}\)，完整证明见 [^coppersmith97]。

一元构造可拆成三步：

1. shift 将“模一次消失”抬高到“模 \(N^t\) 消失”。
2. suitable shift 集合构成三角格，行列式有闭式。
3. LLL 短向量配合 Howgrave–Graham 判据，将模零转为整数零。

后面通用骨架里的 \(M_m\)、\(t_m\)、\(p_0\) 全是对这三个动作的推广。

### 多元为什么难

一元时自然的 shift 族是 \(x^i f(x)^j N^{t-j}\)，多元情形则没有唯一选择。给定单项式 \(\lambda\)，候选 shift

\[
F_{\lambda,\ell}=\frac{\lambda}{\prod_j\operatorname{LM}(f_j)^{\ell_j}}\prod_j f_j^{\ell_j}
\]

必须同时满足整除条件 \(\prod_j\operatorname{LM}(f_j)^{\ell_j}\mid\lambda\) 与支撑包含 \(\operatorname{supp}(F_{\lambda,\ell})\subseteq M_m\)。两者互相制约，\(\ell\) 越大模幂越高，但展开后的支撑也越容易超出 \(M_m\)。手工方法（Herrmann–May、Jochemsz–May、Boneh–Durfee）依赖具体多项式结构挑选 \(\ell\)，换一个方程结构就得重新设计。

Algorithm 2 对每个 \(\lambda\) 枚举可行的 \(\ell\)，选取使 \(\langle\mathbf{e},\ell\rangle\) 最大者。Equation (3) 还允许各同余使用不同的 \(e_j\)，而 Meers–Nowakowski 的 Automated Coppersmith 固定 \(t_m=m\)。[^meers]

高模幂同余来自理想幂。若原始同余为 \(\tilde f_i\equiv0\pmod M\) 且 \(I=\langle\tilde f_1,\dots,\tilde f_s\rangle\)，则 \(I^q\) 中任意多项式在公共根处均模 \(M^q\) 为零。MIHNP 4/5 样本中的 \(f_{1234}\equiv0\pmod{M^2}\) 正是这样产生的，equation (3) 用不同的 \(e_j\) 记录了消元产物的模幂结构。

到了多元情形，shift 选择本质上是组合优化。每个 \(\lambda\) 在各个坐标方向上距 \(M_m\) 边界的余量有限，选用 \(\ell_j\) 次 \(f_j\) 换取模幂权重 \(e_j\)，代价是支撑向各 facet 方向扩张。手工攻击中的 \(x\)-shift、\(y\)-shift 与 mixed shift 都是在凭经验分配这份预算。项序 \(\prec\) 因此直接影响结果。改变 \(\prec\) 会改变 \(\operatorname{LM}(f_j)\)，进而改变除法消去的指数和支撑扩张方向。同一个多项式和同一个 \(P\) 换用不同首项时，对应的 \(\Delta_t(f_j)\) 与渐近界都会改变，后文 LCG 例子中的 \(1/2-1/k\) 与 \(1/3\) 正是由此拉开差距。

## Coppersmith 的骨架：从 shift 族到行列式条件

### shift 多项式与 feasible exponent vectors

monic 保证 \(\operatorname{LM}(f_j)\) 系数为 1，使 suitable set 的对角元恒为 1。\(0\in A(f_j)\) 则保证 \(\ell=0\) 永远可行，并支撑后文 Lemma 7 中的整除条件 \(\beta-\alpha(\ell)\in\mathbb{Z}_{\ge0}^k\)。

对每个单项式 \(\lambda\in M_m\) 与指数向量 \(\ell=(\ell_1,\dots,\ell_n)\in\mathbb{Z}_{\ge 0}^n\)，如果 \(\prod_j \operatorname{LM}(f_j)^{\ell_j}\mid \lambda\)，定义候选 shift

\[
F_{\lambda,\ell}(x) := \frac{\lambda}{\prod_{j=1}^{n}\operatorname{LM}(f_j)^{\ell_j}} \prod_{j=1}^{n} f_j(x)^{\ell_j}.
\]

如果还有 \(\operatorname{supp}(F_{\lambda,\ell})\subseteq M_m\)，就称 \(\ell\) 对 \(\lambda\) feasible，全体记作 \(S_m(\lambda)\)。每个 \(\lambda\) 取使加权指数最大的 feasible vector：

\[
r_m(\lambda):=\max\left\{\langle\mathbf{e},\ell\rangle \mid \ell\in S_m(\lambda)\right\},
\]

再取全局最大值 \(t_m:=\max_{\lambda\in M_m}r_m(\lambda)\)。最终为 \(\lambda\) 选出的 shift 是

\[
g_\lambda(x):=M^{\,t_m-r_m(\lambda)}F_{\lambda,\ell^\lambda}(x).
\]

这样构造的 \(\mathcal{G}_m=\{g_\lambda\}_{\lambda\in M_m}\) 是一个 \((M_m,\prec)\)-suitable set，每个 \(g_\lambda\) 的支撑都落在 \(M_m\)，首项单项式恰好是 \(\lambda\) 且首项系数为 1。这就是后面格基三角化的全部原因。

### suitable set 给出三角格

把 \(g_\lambda(x_1X_1,\dots,x_kX_k)\) 的系数向量按 \(M_m\) 的单项式顺序排成行，列按同一顺序索引，就得到 Coppersmith 格 \(L_m\)。将行与列均按 \(\prec\) 升序排列后，\(g_\lambda\) 的支撑全在 \(\preceq\lambda\) 且对角元为 1，第 \(\lambda\) 行在 \(\lambda\) 列右侧全为 0。基矩阵自然呈下三角阵，行列式直接等于对角元乘积，

\[
\det(L_m)=\prod_{j=1}^{k}X_j^{\,p_j(m)}\,M^{\,p_M(m)},
\]

其中

\[
p_j(m)=\sum_{x_1^{i_1}\cdots x_k^{i_k}\in M_m} i_j,
\qquad
p_M(m)=\sum_{\lambda\in M_m}\left(t_m-r_m(\lambda)\right).
\]

定义 \(p_0(m):=\sum_{\lambda\in M_m}r_m(\lambda)\) 后，有恒等式 \(p_M(m)=t_m|M_m|-p_0(m)\)。每个 \(\lambda\) 的模数总目标都是 \(t_m\)，扣掉 shift 用掉的 \(r_m(\lambda)\)，剩余部分由补齐因子 \(M^{t_m-r_m(\lambda)}\) 承担。

这里 \(p_j(m)\) 只依赖 \(M_m\) 的几何形状，统计第 \(j\) 个坐标在格点上的一阶矩，与输入多项式无关。多项式支撑、项序和模幂权重全部通过 \(p_0(m)\) 进入行列式。小根界的左侧衡量区域本身的变量缩放成本，右侧衡量 shift 从中提取的模幂收益，大尺度下两者各自收敛为 Theorem 4 中的体积分。

由于为某个 \(\lambda\) 选取更大的 \(\ell\) 不会消耗其他单项式的额度，各 \(\lambda\) 之间没有资源竞争。Algorithm 2 因此可以逐点最大化 \(r_m(\lambda)\)，再由 suitable set 的三角结构把局部最优值累加为全局行列式。论文所谓固定 \(M_m\) 下的最优，也仅指这类 suitable shift 选择最大化了 \(p_0(m)\)，不涵盖跨行组合或其他格基构造。

### Howgrave–Graham 到渐近界

> **Howgrave–Graham.** 设 \(g\) 至多有 \(\omega\) 个非零单项式。若 \(g(x^{(0)})\equiv 0\pmod N\)，且缩放范数满足 \(\|g(x_1X_1,\dots,x_kX_k)\| \lt N/\sqrt{\omega}\)，则 \(g(x^{(0)})=0\) 在整数上成立。[^hg]

每个 \(g_\lambda\) 在 \(x^{(0)}\) 处模 \(M^{t_m}\) 为零。LLL 给出的短向量配合 Howgrave–Graham 判据，可以让若干辅助多项式在整数上同时消失。要同时拿到 \(k\) 个辅助多项式，论文用的是带 \(1/(\dim(L)+1-k)\) 指数的条件：

\[
2^{\frac{\dim(L)(\dim(L)-1)}{4(\dim(L)+1-k)}}
\det(L)^{\frac{1}{\dim(L)+1-k}}
\lt \frac{M^{t_m}}{\sqrt{\dim(L)}},
\]

两边取 \(\dim(L)+1-k\) 次方并代入 \(\dim(L)=|M_m|\)，模数的有效指数化为 \(t_m(|M_m|+1-k)=t_m|M_m|-(k-1)t_m\)。在 \(M\) 足够大时将常数因子收进 \(\varepsilon\)，可解条件简化为

\[
\det(L_m) \lt M^{\,t_m|M_m|-(k-1)t_m-\varepsilon},
\]

代入行列式并消去 \(M^{\,t_m|M_m|}\)，得到

\[
\prod_{j=1}^{k} X_j^{\,p_j(m)} \lt M^{\,p_0(m)-(k-1)t_m-\varepsilon}.
\]

渐近分析因此归结为 \(p_j(m)\)、\(p_0(m)\) 与 \(t_m\) 的阶数估计。

在 \(m, M\to\infty\) 的极限中，LLL 的 \(2\)-幂因子、\(\sqrt{\dim(L)}\) 以及为拿到 \(k\) 个辅助多项式付出的 \((k-1)t_m\) 都会被高阶项或 \(\varepsilon\) 吸收。在有限模数下，这些常数和按 \(m^k\) 增长的格维数却直接决定规约能否通过 HG 阈值，例如论文 Table 2 中 MIHNP 3 样本，\(m\) 从 2 增到 4 时渐近公式不变，格维数却从 27 跳到 125，运行时间从 0.15 秒涨到 94.73 秒。

## 把 shift 选择重写成一个 LP

把每个 \(r_m(x^\beta)\) 写成一个整数线性规划，再缩放成只依赖连续点 \(x\in P\) 的线性规划。

### 从 support containment 到 J-set

对 \(\ell\in\mathbb{Z}_{\ge 0}^n\)，记

\[
A(\ell):=\sum_{j=1}^{n}\ell_j A(f_j),
\qquad
\alpha(\ell):=\sum_{j=1}^{n}\ell_j\alpha_j.
\]

cancellation-free 条件保证 \(A(f_1^{\ell_1}\cdots f_n^{\ell_n})=\ell_1A(f_1)+\cdots+\ell_nA(f_n)\)，于是候选 shift 的指数集是

\[
A\left(F_{[x^\beta,\ell]}\right)=\beta-\alpha(\ell)+A(\ell).
\]

定义

\[
J_\ell^{(m)}:=\left\{x^\beta \mid \beta-\alpha(\ell)+A(\ell)\subseteq B_m\right\},
\]

其中 \(B_m=mP\cap\mathbb{Z}^k\) 是 \(M_m\) 的指数集。立即得到等价关系：

> **Lemma 7.** \(\ell\in S_m(x^\beta)\) 当且仅当 \(x^\beta\in J_\ell^{(m)}\)。

若 \(\ell\in S_m(x^\beta)\)，候选 shift 的指数集为 \(\beta-\alpha(\ell)+A(\ell)\)，因此包含关系成立。反过来，若 \(x^\beta\in J_\ell^{(m)}\)，由 \(0\in A(\ell)\) 得 \(\beta-\alpha(\ell)\in B_m\subseteq\mathbb{Z}_{\ge0}^k\)，等价于整除条件 \(x^{\alpha(\ell)}\mid x^\beta\)，其余部分即为支撑包含。可行性至此完全转为指数集包含关系。

Lemma 7 在 cancellation-free 条件下消去了系数，把多项式乘法压成支撑集合的 Minkowski 和，把整除压成指数向量的逐坐标比较。这一假设要求对所有非负指数向量 \(\ell\) 都不发生支撑塌缩。一旦真实乘积发生系数相消，用 \(\ell_1A(f_1)+\cdots+\ell_nA(f_n)\) 替代真实支撑就会把部分本可行的 shift 误判为不可行。有限层的 Algorithm 2 直接展开乘积检查实际支撑，不依赖该假设；渐近层无法枚举无穷多个 \(\ell\)，只能用这一组合等式换取闭式分析。

### 逐点 ILP 与缩放 LP

把 \(P\) 写成不等式描述 \(P=\{x\in\mathbb{R}^k\mid \langle a_t,x\rangle\le b_t,\ \forall t\in T\}\)，则 \(mP\) 的约束是 \(\langle a_t,x\rangle\le mb_t\)。对每个 facet \(t\) 与每个 \(f_j\)，定义支撑相对首项的凸偏移

\[
\Delta_t(f_j):=\max_{u\in A(f_j)}\langle a_t,\,u-\alpha_j\rangle.
\]

因为 \(\alpha_j\in A(f_j)\)，恒有 \(\Delta_t(f_j)\ge 0\)。任意 \(u\in A(\ell)\) 都可写成 \(u=\sum_j\ell_ju_j\)（\(u_j\in A(f_j)\)），于是

\[
\begin{aligned}
\langle a_t,\beta-\alpha(\ell)+u\rangle
&=\langle a_t,\beta\rangle+\sum_{j=1}^{n}\ell_j\langle a_t,u_j-\alpha_j\rangle.
\end{aligned}
\]

两边对 \(u\) 取最大，右边每个 \(j\) 独立，得到

\[
\begin{aligned}
\max_{u\in A(\ell)}\langle a_t,\beta-\alpha(\ell)+u\rangle
&=\langle a_t,\beta\rangle+\sum_{j=1}^{n}\ell_j\Delta_t(f_j).
\end{aligned}
\]

cancellation-free 同样保证这里的 Minkowski 和不塌缩（\((1+x)(1-x)=1-x^2\) 即为反例，塌缩时会低估可行性）。逐点取最大后，可行性约束化为线性不等式，\(r_m(x^\beta)\) 成为整数线性规划

\[
\begin{aligned}
r_m(x^{\beta}) = \max_{\ell\in\mathbb{Z}^n}\ &\langle\mathbf{e},\ell\rangle\\
\text{s.t.}\ &\sum_{j=1}^{n}\ell_j\,\Delta_t(f_j)\le m b_t-\langle a_t,\beta\rangle,\quad \forall t\in T,\\
&\ell_j\ge 0,\quad 1\le j\le n.
\end{aligned}
\]

把 \(\beta\) 与 \(m\) 同时缩放，令 \(x=\beta/m\) 并把整数变量 \(\ell\) 换成连续变量 \(\tau\)，就得到定义在 \(P\) 上的 LP

\[
\begin{aligned}
\varphi_P(x) = \max_{\tau\in\mathbb{R}^n}\ &\langle\mathbf{e},\tau\rangle\\
\text{s.t.}\ &\sum_{j=1}^{n}\tau_j\,\Delta_t(f_j)\le b_t-\langle a_t,x\rangle,\quad \forall t\in T,\\
&\tau_j\ge 0,\quad 1\le j\le n.
\end{aligned}
\]

这个 LP 对每个 \(x\in P\) 都有有限最优解。首先 \(\tau=0\) 可行。其次，\(P\) 的有界性保证了每个变量都有上界。固定 \(j\) 并取支撑中的 \(u_j\ne\alpha_j\)，若所有 facet 都满足 \(\langle a_t,u_j-\alpha_j\rangle\le0\)，则从 \(P\) 内任一点沿 \(u_j-\alpha_j\) 出发的射线仍留在 \(P\) 内，与有界性矛盾。因此必存在 \(t_j\) 使 \(\Delta_{t_j}(f_j)>0\)，对应约束给出 \(\tau_j\) 的上界，目标函数有界。

整数解与连续解之间只差一个逐分量 floor。精确的夹逼是

\[
m\,\varphi_P\left(\frac{\beta}{m}\right)-\sum_{j=1}^{n}e_j
\le
r_m(x^{\beta})
\le
m\,\varphi_P\left(\frac{\beta}{m}\right).
\]

直观上，\(\varphi_P(x)\) 是点 \(x\) 处每单位 \(m\) 能塞入的最大加权 shift 指数，逐分量向下取整造成的总损失至多 \(\sum_j e_j\)，与 \(m\) 无关。

上界来自直接缩放。ILP 可行解 \(\ell\) 除以 \(m\) 后就是 LP 在 \(\beta/m\) 处的可行解，故 \(\langle\mathbf{e},\ell\rangle=m\langle\mathbf{e},\ell/m\rangle\le m\varphi_P(\beta/m)\)。下界取 LP 最优解 \(\tau^*\)，令 \(\ell_j=\lfloor m\tau_j^*\rfloor\)。由于 \(\alpha_j\in A(f_j)\) 保证了 \(\Delta_t(f_j)\ge0\)，逐分量向下取整只会减小约束左端，不会破坏可行性（若出现负的 \(\Delta_t(f_j)\)，这一步就会失效）。再由 \(\lfloor z\rfloor\ge z-1\)，目标值损失至多 \(\sum_j e_j\)。

这个 rounding 误差能压在 \(O(1)\) 内，还依赖同余方程个数 \(n\) 在 \(m\to\infty\) 时保持固定。如果方程数量随 \(m\) 同步增长，\(\sum_j e_j\) 就不再是常数，Lemma 9 的误差阶需要重估。后文 LCG 应用虽然允许方程个数随样本数 \(k\) 变化，但渐近界是在每个固定 \(k\) 下取 \(m\to\infty\) 算出的，两个极限没有交换。对所有格点求和后，每个点上的 \(O(1)\) 误差总计只有 \(O(m^k)\)，比 \(m^{k+1}\) 主项低一阶，因此在渐近极限中消失。

### 对偶、piecewise affine 与积分

把 LP 写成矩阵形式 \(\max \mathbf{e}^\top\tau\) s.t. \(\Delta\tau\le b-Ax,\ \tau\ge 0\)。它的对偶是

\[
\begin{aligned}
\min\ &(b-Ax)^{\top}z\\
\text{s.t.}\ &\Delta^{\top}z\ge \mathbf{e},\\
&z\ge 0.
\end{aligned}
\]

对偶可行域

\[
Y:=\left\{z\ge 0 \mid \Delta^{\top}z\ge\mathbf{e}\right\}
\]

只由 \(\Delta\) 与 \(\mathbf{e}\) 决定，不依赖 \(x\)，是一个顶点数有限的固定有理多面体。由强对偶与顶点最优性，

\[
\varphi_P(x)=\min_{i}L_i(x),
\]

其中每个 \(L_i(x)=(b-Ax)^{\top}z^{(i)}\) 都是仿射函数。逐点取最小把 \(P\) 切成有限个满维单元格 \(Q_i\)，在每个 \(Q_i\) 上 \(\varphi_P=L_i\)，即 Theorem 2 的分片仿射结构。

具体地，令 \(C_i=\{x\in P\mid L_i(x)\le L_h(x)\ \forall h\}\)。每个差 \(L_i-L_h\) 都是仿射函数，因此 \(C_i\) 是有理多胞体，有限个 \(C_i\) 覆盖 \(P\)。去重后的两个仿射函数不可能在开集上相等，满维单元格的内部互不相交，低维面只在边界上重叠且测度为零。

几何上看，对偶变量 \(z_t\) 是第 \(t\) 个 facet 约束的 shadow price。原问题在点 \(x\) 处的余量是 \(b-Ax\)，点越靠近某个 facet，该方向能容纳的支撑扩张就越少。每个对偶顶点 \(z^{(i)}\) 给出一组 facet 定价，\(L_i(x)=(b-Ax)^\top z^{(i)}\) 是按这组价格算出的收益上界，强对偶保证至少一个顶点把上界压到精确最优值。因此 \(\varphi_P\) 是凹的分片仿射函数，单元格边界对应限制最紧的 facet 组合发生切换的位置。整个逐点优化于是退化为参数只出现在右端项的 parametric LP，先枚举有限个对偶顶点，再判断归一化位置 \(\xi=\beta/m\) 落入哪个 cell。

需要注意低维 cell 在两层中的差异。对积分而言它们测度为零，不影响 \(\sigma_0\)，所以 Algorithm 1 直接过滤低维 cell。但在有限 \(m\) 下，边界上仍有 \(O(m^{k-1})\) 个格点，Algorithm 2 必须保留它们，只是在按 \(m^{k+1}\) 归一化后它们只贡献低阶项。

剩下的求和由 Ehrhart 理论转成积分。对仿射函数 \(L\)，加权格点计数满足

\[
\begin{aligned}
\sum_{\beta\in mP\cap\mathbb{Z}^k} L\left(\frac{\beta}{m}\right)
&=m^k\int_P L(x)\,dx+O(m^{k-1}),
\end{aligned}
\]

这一估计来自 weighted Ehrhart quasi-polynomial（论文 Lemma 6）。一次项满足

\[
\begin{aligned}
\sum_{\lambda\in mQ\cap\mathbb{Z}^k}\langle c,\lambda\rangle
&=m^{k+1}\int_Q\langle c,x\rangle\,dx+O(m^k),
\end{aligned}
\]

常数项则是普通 Ehrhart 计数 \(m^k\int_Q1\,dx+O(m^{k-1})\)，合起来除以 \(m\) 相加即得 Corollary 1。逐 cell 求和时，边界上的格点会被重复计入，但边界是有限个 \((k-1)\) 维有理多胞体的并，格点数至多 \(O(m^{k-1})\)，不改变误差阶。

有理多胞体的格点数随 \(m\) 带有周期波动，不能仅凭普通 Riemann 和直接取极限。Weighted Ehrhart quasi-polynomial 保证了最高次项只由体积分决定，所有周期波动都留在低次系数中。这也是 Meers–Nowakowski 插值路线受周期拖累的原因：直接重建 \(p_0(m)\) 的整个 quasi-polynomial 需要先知道或猜出周期，并为每个余类收集样本。Appendix A 证明了 \(p_0(m)\) 最终确实是 quasi-polynomial，LP 路线与插值处理的是同一个离散函数，只是绕过了重建低阶周期项，直接读出首项系数。

将 Lemma 9 两边对 \(\beta\in mP\cap\mathbb{Z}^k\) 求和，主项给出 \(m\sum_\beta\varphi_P(\beta/m)\)，误差项为 \(O(|mP\cap\mathbb{Z}^k|)=O(m^k)\)。再由 Corollary 2 把求和换成积分，得到

\[
p_0(m)=m^{k+1}\int_P\varphi_P(x)\,dx+O(m^k).
\]

同理 \(p_j(m)=m^{k+1}\int_P x_j\,dx+O(m^k)\)。又因为 \(t_m=O(m)\)，\((k-1)t_m\) 被 \(m^{k+1}\) 吸收，汇总即得主定理：

> **Theorem 4.** 对满维有理多胞体 \(P\subseteq\mathbb{R}_{\ge 0}^k\) 与 \(M_m=\{x^\beta\mid\beta\in mP\cap\mathbb{Z}^k\}\)，Automated Coppersmith 的渐近界系数为 \(\sigma_j=\int_P x_j\,dx\ (1\le j\le k)\) 与 \(\sigma_0=\int_P\varphi_P(x)\,dx\)。对任意足够小的 \(\varepsilon>0\)，可恢复的小根界满足 \(\prod_{j=1}^{k}X_j^{\sigma_j}\lt M^{\sigma_0-\varepsilon}\)。

实现要算的正是这两类积分，\(\sigma_j\) 是多胞体一阶矩，\(\sigma_0\) 是由有限对偶顶点拼出的分片仿射函数积分。

### 依赖拆解与缩放不变性

Theorem 4 的证明之所以简短，是因为核心估计已经拆进 Theorems 1–3 与 Lemma 9，合起来依赖四条：\(p_j(m)\) 以 \(m^{k+1}\int_Px_j\) 为主项，\(r_m(x^\beta)\) 与 \(m\varphi_P(\beta/m)\) 仅差 \(O(1)\)，分片仿射函数 \(\varphi_P\) 适用逐 cell weighted Ehrhart 求和，以及 \(t_m=O(m)\) 使 \((k-1)t_m/m^{k+1}\to0\)。

另一个直接推论是整体缩放不变性。将 \(P\) 换成 \(cP\)（\(c>0\)）时，\(\sigma_j=\int_Px_j\,dx\) 与 \(\sigma_0=\int_P\varphi_P(x)\,dx\) 同按 \(c^{k+1}\) 缩放，界

\[
\prod_jX_j^{\sigma_j}\lt M^{\sigma_0-\varepsilon}
\]

两边指数同乘常数因子，等界比值 \(\delta=\sigma_0/\sum_j\sigma_j\) 不变。放大 \(P\) 只在有限层改变格维数与采样密度，无法改善渐近指数，真正起作用的是 \(P\) 的 facet 方向和相对位置。

## Algorithm 1 怎么算成精确有理数

### 对偶顶点与满维单元格

`asymptotic.py` 基本是对 Algorithm 1 的逐行翻译：

1. `_paper_hrep` 把 Sage `Polyhedron` 的 `A_ineq` 形式转成 \(\langle a_t,x\rangle\le b_t\)。
2. `_delta_matrix` 逐 facet、逐 congruence 计算 \(\Delta_t(f_j)\)。
3. `_dual_vertices` 构造 \(Y=\{\Delta^\top z\ge e,\ z\ge 0\}\) 并枚举有理顶点。
4. `_affine_forms` 从每个顶点构造 \(L_i=(b-Ax)^\top z^{(i)}\)，去重排序。
5. `_full_dimensional_cells` 对每个 \(i\) 取 \(P\cap\bigcap_h\{L_i\le L_h\}\)，只保留 \(\dim=k\) 的单元格。
6. `verify_cell_coverage` 校验单元格互不重叠且体积相加等于 \(\operatorname{vol}(P)\)。
7. `integrate_affine` 对每个单元格与每个坐标轴积分。

```python
from sage.all import Polyhedron, PolynomialRing, QQ, ZZ
from autocopper import Congruence, asymptotic_bound

R = PolynomialRing(ZZ, names=("x",))
x = R.gen()
P = Polyhedron(vertices=[(0,), (1,)], base_ring=QQ)

bound = asymptotic_bound(
    P,
    [Congruence(x + 1)],
    assume_cancellation_free=True,
)

assert bound.variable_coefficients == (QQ("1/2"),)
assert bound.modulus_coefficient == QQ("1/2")
```

返回值还包含精确的 \(\Delta\) 矩阵、对偶顶点、仿射形式与满维单元格。实现不依赖 LattE，积分由多胞体三角剖分与单纯形体积完成。

### 三角剖分上的精确仿射积分

对满维单纯形，体积等于顶点差矩阵行列式的绝对值除以 \(k!\)，

\[
\operatorname{vol}(S)=\frac{|\det(v_1-v_0,\dots,v_k-v_0)|}{k!},
\]

仿射函数在单纯形上的积分等于体积乘以顶点值的平均，

\[
\int_S L(x)\,dx=\operatorname{vol}(S)\cdot\frac{1}{k+1}\sum_{i=0}^{k}L(v_i).
\]

用重心坐标写 \(x=\sum_i\lambda_i v_i\)，其中 \(\lambda_i\ge0\)、\(\sum_i\lambda_i=1\)。仿射函数满足 \(L(x)=\sum_i\lambda_iL(v_i)\)，而 \(\int_S\lambda_i\,dx=\operatorname{vol}(S)/(k+1)\)，代入即得上式。两步都只用 `QQ` 精确有理运算，算出的 \(\sigma_j,\sigma_0\) 是精确分数，无浮点舍入误差。

### 一元 worked example 与 Appendix C 数值

取 \(f=x+1\)、\(P=[0,1]\)。\(A(f)=\{0,1\}\)，\(\alpha=(1,)\)。\(P\) 的两个 facet 是 \(-x\le 0\) 与 \(x\le 1\)，代入

\[
\Delta_t(f)=\max_{u\in\{0,1\}}a_t(u-1)
\]

分别得到 \(1\) 与 \(0\)。原 LP 为 \(\max\tau\) s.t. \(\tau\le x\)，即 \(\varphi_P(x)=x\)。对应对偶是 \(\min xz\) s.t. \(z\ge1,\ z\ge0\)，唯一顶点为 \(z=1\)，给出 \(L(x)=x\)，整个 \([0,1]\) 是一个 cell。积分得

\[
\sigma_1=\int_0^1 x\,dx=\frac{1}{2},
\qquad
\sigma_0=\int_0^1 x\,dx=\frac{1}{2}.
\]

有限层给出同一结果。对 \(\beta=0,\dots,m\)，\(S_m(x^\beta)=\{0,\dots,\beta\}\)，所以 \(r_m(x^\beta)=\beta\)，\(p_0(m)=p_1(m)=m(m+1)/2\)，\(t_m=m\)，\(p_M(m)=m(m+1)/2\)，除以 \(m^2\) 后均收敛到 \(1/2\)。回归测试还检查了收敛方向，\(m=4\) 时 \(\sum r=10>16/2=8\)，有限层从上方逼近 \(\sigma_0\)。API 输出 `sigma_x=1/2 sigma_0=1/2 cells=1`。

更不平凡的是 Appendix C 的四个支撑例子（\(P=[0,1]^2\)、\(\mathbf{e}=(1,1)\)、deglex with \(y\prec x\)），仓库回归测试独立重算了精确 \(\sigma_0\)。

| Exp. | \(\sigma_0\)（精确） | quasi-polynomial 周期 \(T\) | 插值法 | LP 法 |
| --- | ---: | ---: | ---: | ---: |
| 1 | \(2/9\) | 12 | 4.5 s | 0.06 s |
| 2 | \(499/2400\) | 20 | 39.1 s | 0.02 s |
| 3 | \(7/45\) | 30 | 134.3 s | 0.02 s |
| 4 | \(7/52\) | 52 | 2102.1 s | 0.04 s |

表里四个分数都在本机重跑过，与仓库断言一致。Exp. 4 说明了启发式插值为何会失效：\(p_0\) 的 quasi-polynomial 周期是 52，插值必须把 \(m\) 推到 157，此时 \(|M_m|=24964\)，逐个枚举单项式要跑 35 分钟，而 LP 路线在同一例子上亚秒完成。论文 Table 3 记录的正是这个差距。[^paper]

全流程采用 `QQ` 精确算术，既避免了浮点误差误判临近的 cell 边界，也把 \(\Delta\)、对偶顶点、仿射式与体积覆盖检查一并作为可审计结果返回。由于 Algorithm 1 只读取支撑、首项和模幂指数，后文 `paper_applications.py` 用全 1 系数代表多项式核对 Section 4 的渐近系数是合法的，端到端求根仍需原方程的真实系数。

## P 从哪里来

### Newton-type polytopes

小根界主要取决于 \(P\) 的形状而非大小，但在所有有理多胞体上直接优化不可行。论文 §3.4 的启发式是从输入多项式的支撑构造候选法向，

\[
P^{\cup}:=\operatorname{conv}\left(\bigcup_{i=1}^{n}A(f_i)\right),
\qquad
P^{\Sigma}:=\operatorname{conv}\left(\sum_{i=1}^{n}A(f_i)\right),
\]

收集两者的 primitive outward facet normals 作为候选方向 \(\mathcal{N}\)。将一部分方向固定为常数，其余设成可调参数 \(\theta\)，得到参数族

\[
P(\theta)=\left\{x\in\mathbb{R}_{\ge 0}^k \mid \langle v_j,x\rangle\le d_j\ (j\in J^{\text{fix}}),\ \langle v_j,x\rangle\le\theta_j\ (j\in J^{\text{par}})\right\}.
\]

对偶可行域 \(Y=\{\Delta^\top z\ge e,\ z\ge0\}\) 只依赖每个 facet 的法向 \(a_t\)（通过 \(\Delta_t(f_j)\)）和模数指数 \(\mathbf{e}\)，与常数项 \(b_t\) 无关。参数 \(\theta\) 只改变 \(b_t\)，因此 \(Y\) 保持不动，变化的是仿射形式 \(L_i(x)=(b(\theta)-Ax)^\top z^{(i)}\) 以及单元格切法。理论上 \(\varphi_{P(\theta)}\) 可以保留参数作符号积分，但分支数增长极快，CIHNP 的三参数情形已分成 102 个分支，论文因此改用有界域上的有限精度数值优化。

### 参数化多胞体与精确有理网格

实现将有限精度数值优化替换为确定性的精确有理网格搜索，确保搜索过程可复现、可审计。

```python
from autocopper import parameterized_polytope, rational_grid_search

P = parameterized_polytope(
    dimension=2,
    fixed_constraints=[((0, 1), 1)],
    parameter_normals=[(1, -2)],
    parameters=(QQ(1) / 2,),
)

result = rational_grid_search(
    [QQ(n) / 500 for n in range(280, 330)],
    lambda point: liph_x1_exponent(liph_bound(point[0])),
)
```

`rational_grid_search` 逐点求值并返回 `best_parameters`、`best_value` 与完整求值记录。LIPH 的精确最优参数 \(\theta^*=(2\sqrt{223}-10)/33\) 是无理数，精细网格找到 \(301/500\)，与闭式最优值的距离小于 \(10^{-3}\)，指数误差小于 \(10^{-4}\)。参数间距显式控制离散化误差，中间值仍全部保留为有理数。

这一步仍属启发式搜索。\(P^\cup\) 与 \(P^\Sigma\) 的法向只提供一个低维候选族，不保证涵盖所有有理多胞体中的最优形状；网格搜索也只覆盖离散采样点，除非配合闭式求导或完整分片分析，否则不能当作连续全局最优证明。此外，增加 facet 会同时推高 \(|T|\)、\(Y\) 的顶点数与 cell 数，加大 Algorithm 1 和有限格点枚举的开销，论文 Remark 8 也观察到更复杂的 \(P\) 通常只带来边际收益。

## Algorithm 2：有限参数下的 shift 选择

渐近分析只需连续 LP，真正攻击具体模数时则由 Algorithm 2 枚举有限 shift：

1. 对每个 \(\lambda\in M_m\) 枚举满足整除条件与支撑条件的 \(\ell\)。
2. 选使 \(\langle\mathbf{e},\ell\rangle\) 最大的 \(\ell^\lambda\)，记录 \(r_m(\lambda)\)。
3. 取 \(t_m=\max_\lambda r_m(\lambda)\)。
4. 输出 \(g_\lambda=M^{t_m-r_m(\lambda)}F_{\lambda,\ell^\lambda}\)。

```python
from sage.all import PolynomialRing, ZZ
from autocopper import Congruence, select_shifts

R = PolynomialRing(ZZ, names=("x",))
x = R.gen()

family = select_shifts(
    [(0,), (1,), (2,)],
    [Congruence(x + 1)],
    modulus=17,
)

assert family.t == 2
assert [item.shift for item in family.selections] == [
    R(17**2),
    17 * (x + 1),
    (x + 1) ** 2,
]
```

这是论文 Appendix D Example 1。对 \(\lambda=1\)，任意 \(\ell\ge1\) 都有 \(\operatorname{LM}(f)^\ell=x^\ell\nmid1\)，只能取 \(\ell=0\)。对 \(\lambda=x\)，\(\ell=0\) 给出 \(F=x\)，\(\ell=1\) 给出 \(F=f=x+1\)，两者支撑均在 \(M_m\) 内，故取 \(\ell=1\)。对 \(\lambda=x^2\)，\(\ell=2\) 时 \(F=f^2\) 的支撑恰为 \(M_m\)，\(\ell\ge3\) 则超出 \(M_m\)。相应选择见下表。

| \(\lambda\) | feasible \(\ell\) | 选中的 \(\ell\) | \(r_m(\lambda)\) | \(g_\lambda\) |
| --- | --- | --- | ---: | --- |
| \(1\) | \(\{0\}\) | \(0\) | 0 | \(M^2\) |
| \(x\) | \(\{0,1\}\) | \(1\) | 1 | \(M(x+1)\) |
| \(x^2\) | \(\{0,1,2\}\) | \(2\) | 2 | \((x+1)^2\) |

缩放后的格基是

\[
B=\begin{pmatrix}
M^2 & 0 & 0\\
M & MX & 0\\
1 & 2X & X^2
\end{pmatrix}.
\]

对角元乘积是 \(M^2\cdot MX\cdot X^2=M^3X^3\)，与闭式 \(\det=M^{p_M}X^{p_1}\)（此处 \(p_M=3,\ p_1=3\)）一致。实现里的 `_verify_suitable` 会额外核对三项条件：每个 shift 的支撑落在 \(M_m\) 内、首项单项式与选中指数一致且系数为 1、全部首项恰好覆盖 \(M_m\)。只要出现支撑外单项式，三角结构便不再成立，行列式也会偏离闭式值。

与只看支撑几何和连续极限的 Algorithm 1 不同，Algorithm 2 直接操作真实多项式，展开乘积检查实际支撑并输出具体格基。两者可以交叉校验。固定一串递增的 \(m\)，用 Algorithm 2 计算

\[
\frac{p_j(m)}{m^{k+1}},
\qquad
\frac{p_0(m)}{m^{k+1}},
\]

应逐渐收敛到 Algorithm 1 给出的 \(\sigma_j,\sigma_0\)。收敛过程可能伴随周期振荡，有限值既可能从下方也可能从上方逼近极限，例如一元 \(f=x+1\) 在 \(m=4\) 时有 \(p_0/m^2=10/16>1/2\)。小 \(m\) 的单点比值大于渐近系数只说明低阶项尚未消去，不代表突破理论界。

## 端到端管线与护栏

### 缩放格、HG 筛选与 Assumption 1

`auto_coppersmith` 把五步串成一条管线：`select_shifts` → `build_lattice` → `select_auxiliaries` → `solve_auxiliary_system` → `verify_candidates`。

`build_lattice` 的列缩放为 \(\prod_j X_j^{i_j}\)，即把 \(x^\beta\) 列乘上 \(X^\beta\)。它先核对方阵与 suitable-shift 对角线闭式行列式

\[
|\det(B)|=\prod_{\lambda}\left(M^{\,t_m-r_m(\lambda)}X^{\,\beta(\lambda)}\right),
\]

不一致时抛出 `GeometryError`。随后进入规约后端，实际使用的后端及配置写入 `reduction_log`。

短向量按范数排序后逐个重建多项式，按缩放范数的 Howgrave–Graham 条件筛选，

\[
\|g(x_1X_1,\dots,x_kX_k)\|^2\cdot\omega \lt M^{\,2t_m}.
\]

每接受一个多项式就将当前理想转到 \(\mathbb{Q}\) 上检查维数。论文的 Assumption 1 要求辅助多项式生成零维理想，实现将不满足的情况转为显式报错：

- 没有辅助多项式通过 HG 界 → `AssumptionError`。
- 理想维数非零 → `AssumptionError`，绝不声称已恢复根。

候选根还要经过 `verify_candidates` 检查，要求坐标为整数、严格满足 \(|x_j|\lt X_j\)，并逐条满足 \(f_j(x^{(0)})\equiv 0\pmod{M^{e_j}}\)，全部通过才进入 `verified_roots`。

### 严格验证与小例子

```python
from sage.all import PolynomialRing, ZZ
from autocopper import Congruence, auto_coppersmith

R = PolynomialRing(ZZ, names=("x",))
x = R.gen()

result = auto_coppersmith(
    congruences=[Congruence(x - 3)],
    modulus=101,
    bounds=(10,),
    monomial_exponents=((0,), (1,), (2,)),
)

assert result.verified_roots == ((3,),)
```

该 smoke test 覆盖 shifts → lattice → reduction → HG → ideal → verification 的完整路径，线性同余仅用于保持例子最小。

### RSA 已知高位的边界扫描

`tests/test_rsa_known_high_bits.py` 用真实 256-bit 素数构造 \(N=pq\)，已知 \(p\) 的高 64 位，将问题写成 \((A+x)(B+y)-N\equiv0\pmod N\)，随后横扫不同单项式集、项序、模指数与 \(y\) 界。README 记录的边界结果如下：

- square 方案恢复 64 位与 96 位泄漏。
- triangle 方案（\(\{i+j\le m\}\)）加 tight \(y\) bound 稳定到达 112 位。
- 压力测试中 \(m=12\) 在 116 位 20/20 成功，\(m=10\) 在 116 位只有偶发成功，默认扫描在 120 位失败。
- opt-in `--deep` 探测 \(m=18\) 的约 190 维格，一次 probe 跨过 120 位（约 176 s），124 位一致抛出 `AssumptionError`。

渐近界只指明参数方向，有限实例能否恢复仍取决于格维数、项序、\(y\) 界以及 Assumption 1。

### 规约后端与自动回退

`build_lattice` 与 `auto_coppersmith` 支持 `backend="flatter"`（默认）、`"sage"` 或 `"blaster"`。

| 后端 | 接口 | 约束 | 失败行为 |
| --- | --- | --- | --- |
| Flatter | 本机 CLI，fplll 行向量格式 | 可处理超 `int64` 与更大维数 | 自动回退 Sage LLL |
| Sage LLL | `matrix.LLL()` | 无额外依赖 | 基准路径 |
| BLASter | `blaster.reduce_basis` | 所有条目必须在 signed `int64` 内 | 自动回退 Sage LLL |

每次规约后都执行 `same_lattice_transform`，核对规约前后维数与行列式一致，且存在整矩阵 \(U\) 满足 \(U\cdot B=B'\)（行列式相等即保证 \(|\det(U)|=1\)）。Flatter 崩溃、超时或输出形状异常时自动回退 Sage，`reduction_log` 记录实际后端为 `sage[flatter_fallback]`。

在缩放一元格 \((x+1)^k\)、单项式 \(\{1,x,\dots,x^k\}\) 的基准语料上，三个后端得到相同的 Hermite factor。小维度 `int64` 格上 BLASter 最快，大条目格上 Sage 通常最快，Flatter 有 CLI 启动开销但可处理更大输入。本机 2025-07-04 构建的 Flatter 曾触发 SIGSEGV，回退路径在测试中实际生效。

### 论文实验与本地测试的分工

论文 Table 2 在 SageMath 10.8、Apple M2、8 GB 内存上跑了 15 组根恢复实验，格维数从 11 到 165，耗时从 0.01 秒到 94.73 秒，所列实例全部找回正确根。这组实验表明 Assumption 1 在所选参数点上成立，但无法据此推断失败概率或相邻参数的表现。

仓库的常规回归测试侧重公式与实现核对。`test_paper_regressions.py` 校验 Appendix C 分数、一元极限与 LCG 特例，`test_paper_applications.py` 校验 Section 4 的精确指数、参数网格以及 Appendix B 上界，通用端到端测试则跑了 \(x-3\bmod101\) 的最小 smoke test。除自建的 RSA known-high-bits 边界扫描外，单元测试未重跑 Table 2 的 15 个有限格。

## 五个应用的渐近界

论文把 Theorem 4 用到五个具体密码分析问题上，全部改进了已知渐近界。仓库的 `examples/paper_applications.py` 用 unit-coefficient 等价代表多项式（Algorithm 1 只看支撑与首项）重算了这些结果，本机 SageMath 10.6 上全部断言通过。

| 应用 | 论文 Table 1（需泄漏） | 本实现精确指数 \(\delta=\sigma_0/\sum\sigma_j\) |
| --- | ---: | --- |
| CIHNP (CSURF) | 73.38% | \(34411919253/129269133022\approx0.2662\) |
| MIHNP 3 样本 | 54.17% | \(11/24\approx0.4583\) |
| MIHNP 4 样本 | 46.64% | \(112864453/211506008\approx0.5336\) |
| MIHNP 5 样本 | 42.06% | \(77129159/133099713\approx0.5795\) |
| ECHNP 3 样本 | 59.29% | \(11240692687/27605653232\approx0.4072\) |
| LCG 未知乘数 | 50.00% | \(1/2-1/k\to1/2\) |
| LIPH 未知 degree | 79.81% | \(X_1\lt M^{\sqrt{223}/17-23/34}\approx M^{0.20195}\) |

“需泄漏”列沿用论文 Table 1 口径（对应 \(1-\delta\) 的百分数），本实现列给出可直接对账的精确有理值。本机耗时从 0.053 s 到 1.374 s 不等，与论文“秒级完成”的结论一致。

等界 \(X_1=\cdots=X_k=X\) 下，\(\delta\) 是未知部分允许占据的指数比例 \(X\lt M^{\delta}\)，对应已知泄漏比例 \(1-\delta\)。例如 MIHNP 3 样本的 \(\delta=11/24\) 意味着未知低位小于 45.83%，即至少泄漏 54.17%。CIHNP 与 ECHNP 按同一口径换算，LIPH 因 \(X_2=M^{6/17}\) 已固定而单独列出 \(X_1\) 的指数。

若各变量先验界不同，真正决定可解区域的是原始加权乘积 \(\prod_j X_j^{\sigma_j}\lt M^{\sigma_0}\)，单看等界投影 \(\delta\) 并不完整。另外，Table 1 给出的是特定建模、项序和候选多胞体下的更强充分条件，不构成安全性下界，千分位级别的指数提升仍需结合有限维格大小与规约耗时来权衡。

### 从密码问题到 equation (3)

Theorem 4 不负责预处理。MIHNP 需要先用 Gröbner 消元去掉隐藏数 \(\alpha\)，得到关于误差变量的两两同余，4/5 样本还会产生 degree 3、mod \(M^2\) 的同余。ECHNP 则从椭圆曲线点加关系消元，得到共享 nonce 高位与各签名低位之间的多元同余。`paper_applications.py` 使用支撑和首项相同的 unit-coefficient 多项式，因为 Algorithm 1 不读取其余系数。

### 项序与多胞体形状会改变结果

LCG 的例子最能说明项序的影响。\(k\) 个连续输出给出

\[
f_i=x_{i+1}^2-x_ix_{i+2}+a_ix_i+b_ix_{i+1}+c_ix_{i+2}+d_i\equiv0\pmod M.
\]

采用权重 \(w_j=j(k+1-j)\) 的 weighted deglex 可以保证 \(\operatorname{LM}(f_i)=x_{i+1}^2\)。\(x_{i+1}^2\) 的权重为 \(2w_{i+1}\)，\(x_ix_{i+2}\) 的权重为 \(w_i+w_{i+2}\)，两者之差恒为

\[
\begin{aligned}
2w_{i+1}-(w_i+w_{i+2})
&=2(i+1)(k-i)-[i(k+1-i)+(i+2)(k-i-1)]\\
&=2,
\end{aligned}
\]

其余单项式的权重更低，因此首项稳定为 \(x_{i+1}^2\)。普通 deglex 不区分这几项，\(x_ix_{i+2}\) 按变量序成为首项后，界会跌到 \(M^{1/3}\)。配合单纯形 \(\sum_jx_j\le1\)，LP 最优值函数为全局仿射函数

\[
\varphi_P(x)=\frac{1}{2}\sum_{j=2}^{k-1}x_j,
\]

论文 Remark 10 指出此时对偶可行域 \(Y\) 只有一个顶点，因此 \(\varphi_P\) 全局仿射而无需分片。两个积分都是 Dirichlet 积分的特例，

\[
\begin{aligned}
\int_{\Delta_k}x_1^{a_1}\cdots x_k^{a_k}\,dx
&=\frac{a_1!\cdots a_k!}{(k+\sum a_i)!},
\end{aligned}
\]

其中 \(\Delta_k=\{x\ge0,\ \sum x_i\le1\}\)。取 \(a_j=1\)、其余为 0 得 \(\sigma_j=1/(k+1)!\)，代入 \(\varphi_P=(1/2)\sum_{j=2}^{k-1}x_j\) 得 \(\sigma_0=(k-2)/(2(k+1)!)\)，等界下 \(\delta=\sigma_0/(k\sigma_j)=1/2-1/k\)，即

\[
X\lt M^{\frac{1}{2}-\frac{1}{k}}.
\]

仓库对 \(k=4\) 做了特化，权重取 \((4,6,6,4)\)，输入两个同余，并断言 \(\sigma_j=1/120\)、\(\sigma_0=1/120\)、\(\delta=1/4\)。权重 \(w_j=j(k+1-j)\) 来自对递推结构的分析，并非 Algorithm 1 自动搜索所得。自动化接管了给定生成元、项序与多胞体后的 shift 组合展开，这些高层设计参数本身仍需调用方提供。

### Appendix B 的全局上界

附录 B 用 layer-cake 表示给出了三个方法内部的上界：

- \(f=xy+ax+by+c\) 时，任意满维 \(P\subseteq\mathbb{R}_{\ge0}^2\) 都满足 \(\delta\le1/3\)，且 \(P=[0,1]^2\) 取等。
- \(f=a_dx^d+\cdots+a_0-y\) 时，\(\delta\le1/(d+1)\)。
- 单个 total degree \(d\) 的模同余在对称等界下满足 \(\delta\le1/d\)。

证明把 \(\varphi_P\) 的超水平集平移到 \(P\) 的切片中，再比较体积并积分。仓库对三条结论均有断言覆盖，Theorem 7 的一元 \(d=3\) 用例得到 \(\delta=1/3\)，三元 \(d=2\) cube 用例得到 \(\delta=1/12\le1/2\)。

Theorem 5 的 \(1/3\) 上界可以直接手推。对 \(f=xy+ax+by+c\)，有

\[
\varphi_P(x,y)=\max\{t\ge0\mid (x,y)-[0,t]^2\subseteq P\}.
\]

记 \(P_t=\{(x,y)\in P\mid\varphi_P(x,y)\ge t\}\)。在 \(x\ge y\) 的半区将 \((x,y)\) 平移到 \((x,y-t)\)，像点仍落在 \(P\cap\{x-y\ge t\}\) 中，另一半区作对称平移，因此

\[
|P_t|\le |P\cap\{|x-y|\ge t\}|.
\]

对 \(t\) 积分并用 layer-cake 表示，得

\[
\int_P\varphi_P\le\int_P|x-y|.
\]

另一方面，\(P\subseteq\mathbb R_{\ge0}^2\) 给出 \(\varphi_P(x,y)\le\min(x,y)\)。将第一个上界取一次、第二个取两次，

\[
\begin{aligned}
3\int_P\varphi_P
&\le 2\int_P\min(x,y)+\int_P|x-y|\\
&=\int_P(x+y).
\end{aligned}
\]

等界指数因而满足

\[
\delta=\frac{\int_P\varphi_P}{\int_Px+\int_Py}\le\frac13.
\]

\(P=[0,1]^2\) 时 \(\varphi_P=\min(x,y)\)，等号成立。由于上界对所有满维 \(P\) 同时成立，继续调整 polytope 或细化 \(\theta\) 网格都无法跨过 \(1/3\) 屏障，想要突破只能更换生成元、项序、预处理方程或底层 lattice 构造。

## 与 cuso、kiona 的边界

三个工具定位在不同层次。

| 工具 | 主要用途 | 输入边界 | 渐近分析 | 有限根恢复 |
| --- | --- | --- | --- | --- |
| `auto-copper` | 复现 Theorem 4 与 Algorithm 1/2 | 共享模数 \(M^{e_j}\) 的 monic 同余系统；渐近层要求 cancellation-free | LP 对偶与分片积分，输出精确有理系数 | HG 筛选、零维理想与逐条模验证 |
| `cuso` | 通用多元小根实例 | 已知模数、未知模数及无模数关系 | 符号预计算与数值参数优化 | primal/dual 格、部分解与递归求解 |
| `kionactf/coppersmith` | 经典 Coppersmith 变体 | 单个模多项式、bounds 与 \(\beta\) | 不提供独立的渐近界 API | univariate、Herrmann–May、Jochemsz–May 模板 |

Meers–Nowakowski 用 Lagrange 插值恢复 \(p_0\) 的 quasi-polynomial，Feng 等人改用 sumset 理论，Ryan 的 `cuso` 路线结合 Gröbner basis、图剪枝与符号预计算，Ding 等人则将渐近系数化为 LP 最优值函数的积分。[^meers] [^feng] [^ryan] [^cuso] [^kiona]

从分工看，三者并非互相替代。`auto-copper` 偏向分析器，输入规范化的同余系统与单项式几何，输出带几何证书的精确渐近系数。`cuso` 面向通用多元求解，接受更宽的关系类型，负责生成 shift、规约并递归找根。`kionactf/coppersmith` 则是经典模板库，提供现成构造与规约后端，把参数与求根策略留给调用者。

## 实现边界与没有覆盖的东西

### 假设与诊断边界

在代码层，`asymptotic_bound` 强制要求传入 `assume_cancellation_free=True`。渐近公式依赖 \(A(f^\ell)=\ell A(f)\)，实现不对任意输入自动判定该性质（\((1+x)(1-x)=1-x^2\) 即为最小反例），因此由调用方显式确认。有限层的 Algorithm 2 直接展开乘积检查支撑，无需此声明。

monic 约束也有具体作用。若首项系数不为 1，三角格对角线上会引入额外系数因子，除以 \(\operatorname{LM}(f_j)^{\ell_j}\) 时也不能再按纯单项式处理。在模 \(M^{e_j}\) 下归一化要求首项系数可逆，若其与模数有公因子，归一化本身就可能泄漏因子或改变原问题。论文限定输入为 monic，避开了这条分支。

辅助多项式生成零维理想（Assumption 1）仍是启发式假设。实现用 `GeometryError`、`reduction_log`、`AssumptionError` 和 `verified_roots` 将几何校验、格规约、理想维数与原同余复验四个阶段分开记录，便于定位失败原因。整个仓库从 equation (3) 起步，不含协议到同余系统的 Gröbner 预处理，也不在所有有理多胞体或项序上做全局搜索。

### 实现清单的未覆盖项

`docs/2026-1027.md` 文末的 implementation checklist 是较早快照。仓库后续补进了 `test_paper_applications.py`，CIHNP、MIHNP 3/4/5、ECHNP、LIPH 的精确指数、局部有理网格以及 Appendix B Theorems 5–7 均已具备断言，直接照搬旧清单会把这些项目误列为缺失。

按当前测试目录核对，尚未覆盖的部分如下：

- Table 2 的 15 组有限 LLL 根恢复实验未完整参数化。
- Appendix A 的 parametric Presburger 与 eventual quasi-polynomial 证明缺少可执行校验。
- \(P^\cup/P^\Sigma\) 的自动构造到参数搜索未覆盖全部论文实例，部分测试直接手写目标 \(P\)。
- Appendix E.2 从密码关系到 MIHNP/ECHNP 多项式的消元恒等式缺少独立符号验证。
- Algorithm 2 的多多项式、多模幂指数路径缺少与 Section 4 同等复杂度的端到端攻击测试。

论文转写、代码、测试与笔记会独立演化，静态 checklist 很容易与代码现状漂移，新增测试时最好同步更新缺口列表或由测试清单自动生成覆盖映射。

## 小结

Coppersmith 的格构造、短向量与 Howgrave–Graham 判据本身没有变化。ePrint 2026/1027 解决的是渐近界系数的精确计算：

\[
\text{shift 可行性}
\longrightarrow
\text{逐点 ILP}
\longrightarrow
\text{缩放 LP}
\longrightarrow
\text{对偶顶点}
\longrightarrow
\text{Ehrhart 积分}.
\]

LP 最优值函数 \(\varphi_P\) 在有限个有理单元格上仿射，\(\sigma_0=\int_P\varphi_P\) 与 \(\sigma_j=\int_Px_j\) 因而可用精确有理算术求出。`auto-copper` 在此之上校验了 suitable set、行列式、HG 范数、零维理想与候选根的模关系，未覆盖的有限实验与符号校验仍如上节清单所列。

[^paper]: Zhaopeng Ding, Zhaopeng Dai, Baofeng Wu, Yanshuo Zhang, Kejun Zhang, *Computing Asymptotic Bounds for the Automated Coppersmith Method via Linear Programming*. 项目内文件 `2026-1027.pdf`，逐段转写见 `auto-copper/docs/2026-1027.md`。
[^meers]: Jasper Meers and Julian Nowakowski, *Solving the Hidden Number Problem for CSIDH and CSURF via Automated Coppersmith*, ASIACRYPT 2023.
[^feng]: Yaoan Feng, Hongda Luo, Qing Chen, Abderrahmane Nitaj, Yanbin Pan, *Computing Asymptotic Bounds for Small Roots in Coppersmith's Method via Sumset Theory*, CRYPTO 2025.
[^ryan]: Keegan Ryan, *Solving Multivariate Coppersmith Problems with Known Moduli*, EUROCRYPT 2025.
[^hg]: Nicholas Howgrave-Graham, *Finding Small Roots of Univariate Modular Equations Revisited*, 1997.
[^cuso]: Keegan Ryan 等, `keeganryan/cuso`, 论文 ePrint 2024/1577 的实现, v0.4.0, LGPL-3.0-or-later. https://github.com/keeganryan/cuso
[^kiona]: `kionactf/coppersmith`, Apache-2.0, 依赖并参考 defund、josephsurin、jvdsn/crypto-attacks。https://github.com/kionactf/coppersmith
[^coppersmith97]: Don Coppersmith, *Small Solutions to Polynomial Equations, and Low Exponent RSA Vulnerabilities*, EUROCRYPT 1997 / Journal of Cryptology 10(4), 1997.

