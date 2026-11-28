# Vela 20h 代数赛题设计复盘：为什么 Sage wall 不是玩家下界


这份复盘处理一个还没通过的 Vela 20h 代数赛题设计。交付物必须是静态白盒附件 `chall.py + output.txt`：玩家只从公开二次型、公开的饱和 Macaulay 表和 seal 中恢复隐藏代数对象，并完成一个公开 canonical 的高成本线性代数对象。目标是把完整的 attachment-only 时间控制在 \(18\)--\(22\) 小时，而不是让 author intended solver 碰巧跑满这么久。

文章的证据分成三层，后文始终分开使用。`paper/proved` 只依赖维数、秩、理想、簇或多项式恒等式；`small-field measured` 是 GF\((3)\)、GF\((3^2)\) 或 GF\((3^8)\) 上的合同、负向筛选和 rank/kernel 测量；`target-field measured` 是 GF\((3^{51})\) 上完成的 wall、RSS、swap、exit 与 residual。正式 20h 只能由最后一类判定，小域合同不能外推安全时间。

最关键的修正是：历史 Sage/PARI wall 不是安全下界。同一张 Mark III \(3528\times2304\) D7 表，Sage right-kernel 约 \(20\) 小时，FLINT dense rank/rref 约 \(450\) 秒。当前 N10/M5 的 D10 guard 在 FLINT 悲观 dense-rank 缩放下只有约 \(3.08\) 小时，因此很可能是 still too easy，而不是可发布。

<!--more-->

## 20h 赛题要求的是一个玩家下界

静态白盒赛题的危险在于，出题方容易把“自己的官方 solver 慢”误当成“玩家的最优攻击慢”。Vela 的五个 acceptance 条件把这个差别写得比普通 solve path 更严格：

1. 存在隐藏代数对象 \(O\)；
2. \(O\) 可由公开二次型唯一、确定地恢复；
3. 恢复 \(O\) 后，还必须执行公开 canonical 的昂贵线性代数对象；
4. 该对象在优化 C/FLINT 后端下稳定落在 \(18\)--\(22\) 小时；
5. 已知 \(O\) 或 proper shadow 不能绕过该 canonical 对象。

第 3 和第 5 条是关键。若已知 \(O\) 后 guard 变成五个 vinegar 变量的轻量系统，或者 hidden-frame 对象与公开坐标对象没有严格绑定，那么恢复 \(O\) 就等同于拿到了 flag 的大部分。第 4 条进一步要求使用优化后端；Sage 可以用于 correctness、rank-profile discovery、小域 negative screen 和 author generation，但不能单独作为安全下界的计时证据。

| Evidence | 能证明什么 | 不能证明什么 |
|---|---|---|
| `paper/proved` | 维数、秩、理想、簇与恒等式的代数结论 | 具体实现在这个域上实际需要多少 wall |
| `small-field measured` | 合同正确、rank/kernel 匹配、负向筛选 | GF\((3^{51})\) 的安全或耗时 |
| `target-field measured` | 已完成的 target-field wall、RSS、residual | 未运行候选的泛化，或 Sage 计时就是优化下界 |

这条表不是装饰。Mark III 的失败、Candidate A 的 Wiedemann 攻击、N10/M4 的 syzygy 和 N10/M5 的 FLINT gate，都对应某一层证据被越界使用。

## UOV 隐藏油空间与饱和 Macaulay 表

冻结域是

$$p=3,\qquad K=\mathbb F_{3^{51}},\qquad m(x)=x^{51}+2x+1.$$

向量空间 \(V=K^N\)。公开对象是 \(m\) 个二次型

$$q_0,\dots,q_{m-1}\in\operatorname{Sym}^2(V^*),$$

每个 \(q_k\) 唯一对应对称矩阵 \(C_k\)，即

$$q_k(x)=x^\top C_k x.$$

隐藏油空间 \(O\le V\) 的维数是 \(M\)。UOV 的代数签名是：存在 \(O\) 的基矩阵 \(B_O\)，使

$$B_O C_k B_O^\top=0$$

对所有 \(k\) 成立。把 \(O\) 对齐到前 \(M\) 个坐标后，每个 \(C_k\) 的左上 \(M\times M\) 块为零；也就是说，hidden frame 下不存在纯油-油单项式。

为了把“缺少纯油-油项”变成可计算的线性代数条件，设计使用饱和商

$$\mathcal A=K[x_0,\dots,x_{N-1}]/(x_0^3,\dots,x_{N-1}^3).$$

这样单项式指数都落在 \(\{0,1,2\}\)。令

$$A_D=\left\{x^\alpha:\alpha_i\in\{0,1,2\},\ \sum_i\alpha_i=D\right\},$$

其大小为

$$H_N(D)=[t^D](1+t+t^2)^N.$$

对次数 \(D\)，expansion table 把“公开形式乘以低次饱和单项式”的系数排成矩阵：

$$M_D:A_{D-2}\otimes Q\longrightarrow A_D,\qquad (a,k)\longmapsto\left([x^b](x^a q_k)\right)_{b\in A_D}.$$

若 \(r_D=|A_{D-2}|\)、\(c_D=|A_D|\)，则

$$M_D\in K^{(m r_D)\times c_D}.$$

右核 \(M_D z=0\) 等价于

$$[x^b](x^a q_k\cdot z)=0$$

对每个行 \((a,k)\) 成立。这里 \(z\) 被解释成次数 \(D\) 的饱和多项式，乘法和系数读取都在 \(\mathcal A\) 中完成。

family kernel 是直接由 hidden frame 推出的下界：因为没有纯油-油项，任意纯油单项式所在列都是零列。因此

$$\dim\ker M_D\ge H_M(D).$$

一个可用的 intended recovery 参数还必须更干净：

$$\dim\ker M_D=H_M(D).$$

如果右核更大，说明存在 family kernel 之外的 syzygy；纯油块提取会退化，旧式 bounded-saturated-lift recovery 不能保证唯一解释。

## Mark III：22:07:24 为什么不是玩家下界

Mark III 选择

$$N=9,\qquad M=4,\qquad D^*=7,$$

此时 \(H_4(7)=4\)，D7 表在 published-coordinate frame 是 \(3528\times2304\)。历史 Sage intended solver 的总 wall 记录是约 \(22:07:24\)，其中 D7 oil recovery 约 \(20\) 小时，D6 fingerprint 约 \(1.9\) 小时。

这个数字是 completed intended-path measurement，但它没有回答玩家最优路线。设计报告把 Beullens-style intersection/reconciliation 路线列为更便宜的 known route：把恢复 \(O\) 变成求公开二次型的 common totally isotropic space，最佳已知成本估计为 \(2.5\)--\(4\) 小时。这一项目前是 estimated，不是作为单一 canonical run 测得；它足以关闭 Mark III 作为 20h release，但不应被写成一次已完成的攻击实验。

这里的教训不是 D7 表有 bug。代数上，D7 表仍然可以恢复 \(O\)；安全上，一个可以被较低维 quadratic-form intersection 直接攻击的结构，不能靠“让官方解更贵”达到 20h。intended solve time 和 player lower bound 是两个对象。

## Fixed-minor guard 的 known-O 边界

为了在已知 \(O\) 后仍保留 heavy object，fixed-minor guard 不再绑定 hidden frame，而是用 published coordinates 中冻结的索引集 \((R,C)\) 取

$$T=M_D[R,C].$$

seal 绑定到

$$\operatorname{SHA256}\left(\text{domain}\parallel\operatorname{FE}(\det T)\right).$$

问题转向：已知 \(O\) 能否便宜得到 \(T\) 的 determinant。设计记录给出的 minor-ratio 关系是：若 \(M_D\) 的右核由 \(v\) 生成，且取最大行集 \(R\)、\(|R|=c-1\)，对省略列 \(f\) 记 \(C_f\) 为除 \(f\) 外的列集，则

$$\det M_D[R,C_f]=\varepsilon_f\,\tau_R\,v_f.$$

这里 \(\varepsilon_f\) 是列顺序给出的符号，\(\tau_R\) 是与 \(f\) 无关的未知非零标量。因此：

- 已知 \(O\) 可以得到 family-kernel 向量 \(v\)；
- 从 \(v\) 可以得到 maximal minors 的比值；
- 比值不直接给出共享绝对标量 \(\tau_R\)。

这是 fixed-minor guard 能提供的唯一剩余困难。安全结论还需要证明 \(\tau_R\) 不能由 Schur complement、相邻 minor update、basis scaling、稀疏 LU 或 block Wiedemann 廉价恢复；设计记录把这个审计标记为 open，而不是 solved。

Candidate A 试图用 \(2300\times2300\) 固定 minor 充当该 guard，被 target-field scalar Wiedemann 攻破：

```text
degree = 2300
build = 1.234s
Krylov = 4820.723s
Berlekamp-Massey = 130.392s
replay = 1642.937s
wall = 1:51:24
residual_zero = 1
```

这是 completed target-field attack：矩阵 support 是 `nnz=74551`、密度约 \(1.409\%\)，Krylov/BM/replay 各阶段与 residual 都有记录。结果低于 \(2\) 小时，所以单次 \(2300\) 阶 sparse determinant 不是合格的 guard。

## 放大后的 syzygy：N10/M4 与 N10/M5

把参数放到 \(N=10,M=4\) 后，理论 family kernel 仍然是 \(H_4(7)=4\)，但 D7 表不再满足精确等式。当前 source drop 和总体实验台账记录的是

```text
M_7 rows = 5808
M_7 cols = 4740
full_rank = 4548
kernel_dimension = 192
```

所以右核远大于 \(4\)。旧的 bounded-saturated-lift 无法把纯油块唯一解释成 \(O\)。历史记录中曾把 N10/M4/D7 与 N11/D7 混淆：`1584` 是 N11/D7 满核测量的核维数，而 N10/M4/D7 的实测 rank 是 \(4548\)、nullity 是 \(192\)。本文按实验台账中的后者处理。这个不一致本身也说明，不应在 target-field 未复验时把某一个小域 rank profile 当成结论。

### N10/M4 的额外 syzygy

这里的失败不是矩阵太慢，而是代数结构不对。若只按 `cols - H_M(D)` 猜测 square minor 的大小，会得到 \(4740-4=4736\)；实际 rank profile 给出 \(4548\)。选择非奇异 rank-profile minor 后，GF\((3)\) 的稀疏 `solve_right` 约 \(95.6\) 秒 residual zero。因此 N10/M4/D7 既是 primary recovery 失败，又是 guard 太轻。

### N10/M5/D9 与 D10 的小域门

当前记录中相对干净的正向候选是

$$N=10,\qquad M=5,\qquad m=5,\qquad D_{\text{recovery}}=9,\qquad D_{\text{guard}}=10.$$

D9 recovery 表是

$$M_9:A_7\otimes Q_5\longrightarrow A_9,\qquad M_9\in K^{23700\times8350}.$$

GF\((3)\) 实测：

```text
rank M_9 = 8345
kernel dimension = 5
same_rowspace = True
```

\(5=H_5(9)\)，所以这一参数在小域上修复了 N10/M4 的额外 syzygy。D10 guard 表是

$$M_{10}:A_8\otimes Q_5\longrightarrow A_{10},\qquad M_{10}\in K^{33825\times8953}.$$

GF\((3)\) 实测 rank \(8952\)、kernel \(1=H_5(10)\)，calibrated minor \(T_{10}\in K^{8952\times8952}\) 的 solve residual zero，solve 约 \(198\) 秒、总 wall 约 \(19\) 分钟。

这些数据只说明 D9 recovery 与 D10 guard 的小域 contract 正确。它们不能证明 GF\((3^{51})\) 上需要 18--22 小时。记录中的 N10/M5 GF\((3^{51})\) D9 hidden-frame run 曾因资源门在约 \(2\) 小时停止，D10 calibrated solve 没有形成可用的 completed target-field timing，因此这个候选仍然没有闭合目标域门。

## Canonical incidence：几何好，solver 没有闭环

另一条路线放弃直接构造 D 级 guard，改用一个几何唯一点。令

$$V=K^9,\qquad W=\operatorname{Sym}^2(V^*),\qquad \dim W=45.$$

公开对象是 \(Q\in\operatorname{Gr}(6,W)\)。对 \(O\in\operatorname{Gr}(4,V)\) 定义

$$I_2(O)=\{q\in W:q|_{O\times O}=0\},\qquad \dim I_2(O)=35.$$

秘密 incidence 是

$$\mathcal X(Q)=\{O\in\operatorname{Gr}(4,9):\dim(Q\cap I_2(O))\ge3\}.$$

固定 \(O\) 时，\(\dim(Q\cap I_2(O))\ge3\) 是 Schubert 条件，期望余维为

$$3(45-35-6+3)=21.$$

而 \(\dim\operatorname{Gr}(4,9)=20\)，\(\dim\operatorname{Gr}(6,45)=234\)。universal incidence 的期望维数是 \(233\)；对两个不同 \(O\) 的 double-incidence 层，设计记录给出维数上界至多 \(232\)。因此 paper-level 的结论是 generic conditioned instance 预计只有一个几何点。

几何唯一没有直接给出附件 solver。把 \(O\) 固定在 \(O=[I_4\mid Z]\) 后，系统有 \(20\) 个 \(Z\) 变量和 \(9\) 个 hidden \(\Pi\) chart 变量，形式为

$$F_\ell(Z,Y)=b_\ell(Z)+\sum_k A_{\ell,k}(Z)Y_k=0,$$

其中 \(b_\ell,A_{\ell,k}\) 都是 \(Z\) 的二次多项式。也就是说，这不是 \(30\) 个二次方程，而是 \(29\) 个变量上的 bilinear cubic。GF\((3)\) 上的直接消元记录是 `I.dimension()` \(180\) 秒未完成、`elimination_ideal(Y)` \(240\) 秒未完成、`giac gbasis` \(300\) 秒未完成；first-fall screen 到 \(D=5\) 仍满行秩，所以 first fall degree 大于 \(5\)。

因此 canonical incidence 当前是 geometry-approved semantics，不是 implementation candidate。它有一个局部良好的唯一点，但缺少已证明的 attachment-only solver、generator、output 或 timing。

## FLINT 计时修正与内存墙

真正改变判断的是 backend comparison。对 Mark III 的 \(3528\times2304\) D7 表，同一矩阵在目标域上的记录是：

```text
Sage right-kernel:  about 20h
FLINT nullspace:    290.9s
FLINT dense rank:   456.113s
FLINT dense rref:   453.517s
```

约 \(20\) 小时和约 \(450\) 秒之间的差距是 PARI exact-linear-algebra implementation cost，不是这个矩阵的代数下界。FLINT dense-rank anchor 进一步给出

```text
4000x4000 GF(3^51): 1204.364s
6000x6000 GF(3^51): 3336.570s
```

把 N10/M5 的 \(8952\) 阶 guard 用 \(6000\) 阶 anchor 做悲观三次缩放：

$$3336.570\left(\frac{8952}{6000}\right)^3\approx 3.08\ \text{h}.$$

用 \(4000\) 阶 anchor 则约 \(3.75\) 小时。这是 dense-rank scaling estimate，不是对实际 \(T_{10}\) 完成的一次 optimized attack；但两者都远低于 18h。更麻烦的是，sparse structured solver 通常比 dense rank 更快，所以这条缩放是悲观上界，当前证据下的合理判断是 N10/M5/D10 很可能低于 18h，而不是“只是尚未证明”。

内存也封死了盲目放大参数。FLINT dense GF\((3^{51})\) 的记录约为 \(464\) B/entry，\(6000\times6000\) rank 阶段已接近 \(60\) GB。把 field degree 拉到 \(900\) 时，nullspace 在 \(57\) 分钟内达到约 \(51\) GB 且没有返回。因此不能靠无限加大 matrix order 或 field degree 制造 20h；先撞上的是内存墙。

## 未闭合的 release gate 与下一步

把前面的证据收起来，当前没有候选通过全部 release 门：

```text
static self-contained attachment
+ complete public-only solver
+ strict 2h-24h measured wall
+ 18h-22h target band
+ incidence-recovery, proper-shadow, and sparse/black-box audit
+ two attachment-only player simulations
+ synchronized manifest and leak scan
```

Mark III 的完整历史配对存在，但 reconciliation 路线把它否决；Candidate A 被 \(1:51:24\) 的 target-field Wiedemann 攻击否决；N10/M4 被额外 syzygy 和稀疏 solve 否决；N10/M5 通过小域合同，但 FLINT gate 使它很可能低于 18h；canonical incidence 的几何唯一性成立，却没有自然附件 solver。

下一步不是继续放大 Sage 长任务，而是先做 optimized-backend attack audit：用 FLINT/`flint_helper`、C-level sparse Wiedemann 或结构化消元重新测量 guard，记录 backend、library、compiler flags、线程数、wall、RSS 和 swap。与此同时，known-\(O\)/proper-shadow 审计必须单独处理 shared scalar \(\tau_R\) 能否从 maximal-minor ratio、Schur complement、相邻 minor update 或 basis scaling 中廉价恢复。只有这些攻击门和内存门闭合，才轮到 generator、attachment、official solver、output、manifest 和两次玩家模拟。

> **当前结论**
>
> Sage/PARI wall 是历史实现数据，不是安全下界。N10/M5 的 D9 recovery 与 D10 guard 只在 GF\((3)\) 上通过；FLINT dense-rank scaling 表明 D10 很可能仍低于 18h。20h Goal 尚未完成。

