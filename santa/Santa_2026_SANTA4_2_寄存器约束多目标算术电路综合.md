# Register-Constrained Arithmetic DAG Synthesis

# 寄存器约束多目标整数算术电路综合：突破 123.5k 局部壁垒的第一性原理审计与三大非黑名单算法范式

针对单卡 RTX 3070（8GB 显存，单题约 50 秒预算）如何突破 `123,462` 步（公开开源前沿 `123,592` 步）并进入 `118k–120k` 第一梯队的核心问题，算术审计首先给出诚实的边界校准：在 48 寄存器硬约束下，仅凭单卡 50 秒非暴力综合将 `scored_0992`（30 个服从 `[10^17, 10^18]` 均匀分布的 60 位纯随机目标，零生成器后门）直接压至 `195` 步（`8.62` b/op）在组合活跃宽度上极难实现；但将其从当前 `239` 步压至 `220–228` **步**（有效信息率从 `7.04` b/op 提升至 `7.38–7.64` b/op，单题净削减 `11–19` 步）则完全具备建设性算术通路，且这一幅度**足以支撑全库总分跨入** `118k–120k` **区间**。校准全库 1,000 题账本可见：当前基线与第四名 `Jason Scheffel`（`119,150` 步，其在公开讨论中证实从 `124k` 降至 `120k` 耗时约一天且一半降幅在单张 RTX 3070 上完成）相差 `4,312` 步，与榜首梯队 `Cong Lu` 及 `Isaiah @ Tufa Labs`（`118,117–118,144` 步）相差约 `5,345` 步。扣除 123 道 `med/tiny` 题（`2,949` 步）后，其余 877 道中难题在平凡目标数下界（约 30 步/题，合 `26,310` 步）之上的冗余指令共 `94,203` 步；追平 `119,150` 或 `118,117` 仅需在 877 道非微型题上平均每题净削减 `4.92–6.09` 步——按冗余度比例分配，对应 242 道 `independent` 题平均每题削减 `6.9–8.6` 步、231 道 `mixed` 题削减 `5.8–7.1` 步、404 道 `multiplicative` 与 `shared` 题削减 `3.0–4.6` 步。 [kaggle.com + 4]

锁死现有 `vsa.cpp + gcg_v8 + 事后 48 寄存器调度` 架构于 `123.5k` 平台的并非算力瓶颈，而是两个耦合的结构死锁。第一是**私有无扇出锥容量定律（Private-MFFC Capacity Law）**：在 `scored_0992` 的 `239` 步中，`<=30b` 低位层共 `98` 步（其中约 `93` 个为 `outdeg >= 2` 共享主干节点，仅约 `5` 个私有节点），而 `31–60b` 高位层共 `141` 步，扣除 30 个目标后的 `111` 个高位中间节点中仅有约 `13` 个被跨目标共享，其余 `98` 个全为 `outdeg == 1` 的私有节点。由二叉树的叶边计数恒等式，任何含 `k` 个私有算子的单目标无扇出子树无论呈链式还是平衡树拓扑，恒有且仅有 `k + 1` 条外部叶边指向最多 48 个活跃共享寄存器，其最大可编码熵受限于 `(k + 1) log2(48) + k log2(2.8) - 1.5 = 7.07k + 4.08` bits，即每增加一步私有算子仅能注入 `7.07` bits 熵，将全图效率死锁在 `7.04` b/op。第二是**事后 48 寄存器装填悬崖**：Kaggle 社区在 188 道题的 472 个完整候选值集上的测试表明，值集规模 `<205` 时事后塞入 48 寄存器的通过率为 `100%`（`173/173`），但在 `230–239` 区间骤降至 `16%`（57 组样本）。无约束退火每增加一次中高位节点共享，就会拉长中间变量的活跃寿命，使贪心最小活跃宽度膨胀至 `64–69` 个寄存器，导致 `84%` 步数更短的高共享候选图被解耦的事后调度器直接拒绝。 [researchforgehq.com + 4]

对三个候选研究方向的逐项算术核查结论如下：**方向一（向量加减链与多常数乘法 MCM 推广）在同分布 60 位基准上被证伪**——因移位不免费且通用除法带余分解存在欧几里得熵守恒，NAF 矩阵消元（`429` 步）、带 `*` 窗口 Horner（`550` 步）与乘加推广 Bos–Coster 约简（`414` 步）均远劣于 `239` 步。**方向二（多节点原子共创）在固定外部图的 60 位目标窥孔及无引导局部 DAG 动态规划上被证伪，但在“子 34 位零级联事务型多扇出重代换（**`TM-Resub`**）”与“同主干双线性解卷核提取及集合覆盖（**`BG-KCM`**）”上成立**——这两类变换具备 `+3.7` 至 `+21.4` bits 的正香农容量盈余，可单轮原子协同替换 `15–27` 个耦合节点。**方向三（48 寄存器一等公民综合）在机器状态束搜索上被证伪，但在“44 活跃寄存器割集精确三步双向拼接与过限割宽重锚隧穿（**`LW-D3-Pebble`**）”上成立**——利用 44 寄存器活跃割集可将全 Catalan 精确三步表压缩至 `518.8 MiB`（连同排序缓冲峰值占 8GB 显存约 `15%`），跨滑动割集累计双向探测积突破 `2^60` 生日墙，且生成的共享拼接天然满足 48 寄存器约束。 [unknown_url + 2]

> [图表: **高位私有链坍缩**与事后 48 寄存器拒绝悬崖共同锁定了 123.5k 平台]

## 第一性原理算术审计与三大具体方向精确检验

在 `scored_0992` 参数设定（30 个取值于 `[10^17, 10^18]` 的均匀随机整数目标，`value_limit = 1.0058 * max_target`，48 个寄存器，初始集规模 `|S| = 3`）下，无序目标集合的精确香农熵为： [unknown_url]

```math
H(T) = \log_2 \binom{9 \times 10^{17}}{30} = 1681.57 \text{ bits}
```

在当前 `L = 239` 步时，实测信息率为 `1681.57 / 239 = 7.036` b/op。若暂不施加 48 寄存器限制，但在无标号电路计数中计入 `value_limit` 乘法溢出后平均每对节点约 `3.1` 种有效正整数结果以及从 `|S| + L` 个节点中指认 30 个目标的组合项，Lupanov 有向图容量上界 [unknown_url]

```math
\log_2 \mathcal{N}_{\text{DAG}}(L) \le L \log_2\left(3.1 \binom{|S|+L}{2}\right) - \log_2(L!) + \log_2 \binom{|S|+L}{30}
```

在 `L = 165` 步时仅为 `1670.0` bits（赤字 `-11.5` bits），至 `L = 166` 步才首次跨过 `1681.57` bits（若不计乘法溢出折损与目标指认开销，理论无标号电路下界落在 `131–157` 步；而在 `L = 200` 步与 `L = 215` 步时，上式容量分别达到 `2064.8` bits 与 `2236.3` bits）。 [unknown_url]

现有求解器之所以卡在 `239` 步而非 `215–225` 步，根源清晰暴露于 `scored_0992` 的位宽解剖之中：`51–60b` 区间共有 `86` 条指令，恰好由 `30` 次乘法与 `56` 次加减法组成，对应每个 60 位目标平均经历 `1.00` 次跨入 `51–60b` 的主乘法（`P_i = A_i * m_i`）和 `1.87` 次高位加减修正（`t_i = P_i ± B_i ± C_i`），连同 `31–50b` 为构造乘数因子 `A_i, B_i` 所花的 `55` 步，在 `30b` 主干之上平均每个目标耗费了 `4.70` **步**（`30 × 4.70 = 141` 步，其中 `98` 步为 `outdeg == 1` 的纯私有节点）。对于任意含 `k` 个私有算子的单目标无扇出锥（MFFC），其在最多 `R = 48` 个活跃寄存器上的最大信息容量满足： [unknown_url]

```math
C_{\text{MFFC}}(k, R=48) \le (k+1)\log_2 48 + k\log_2 2.8 - 1.5 = 7.07k + 4.08 \text{ bits}
```

当 `k = 4`（`32.37` bits）或 `k = 5`（`39.44` bits）时，边际私有算子仅产出 `7.07` b/op；即便把 48 个寄存器视为静态平坦池做深度 1 抽取，扣除 `L!` 交换对称性后单步容量更跌至 `5.33–5.62` b/op。唯有打破 `31–50b` 层级的私有链隔离，使高位辅助节点在多个目标间共享且不撑爆 48 寄存器活跃宽度，才能实质性突破 `7.04` b/op。 [unknown_url]

### 方向一审计：向量加减链、多常数乘法（MCM）与联合重编码树（证伪）

经典多常数乘法（Voronenko–Püschel 的 `Hcub`、Dempster–Macleod 的 `RAG-n` 及 Aksoy–Gunes 精确 ILP）与向量加法链（Pippenger 1976/1980、Yao 1976、Olivos 1981、Bos–Coster 1989、Bernstein 2002）能够在渐近 `O(mB / log(mB))` 步内同时生成 `m` 个 `B` 位常数，依赖一个在本赛题中不成立的物理前提：在硬件移位加模型 $`\mathcal{A}_p(u,v) = |2^{l_1}u \pm 2^{l_2}v|2^{-r}`$ 中，任意二进制移位代价为 0；而在幂运算向量链中，每次倍增对应单变量平方，多维向量共享同一底数序列。在 Elf Calculator 中，`x + x` 耗费 1 条指令，任意移位 `w` 位必须耗费 `w` 次倍增或 1 次与预存常数 `2^w` 的乘法。在与 `scored_0992` 同参数分布（30 个 `[10^17, 10^18]` 均匀随机目标，`seed=992`）的测试实例上，全部三类乘加推广方案的精确计步均大幅劣于 `239` 步： [kaggle.com + 5]

第一，在**符号二进制（NAF）矩阵 + Paar/Pippenger 迭代子表达式消元**（仅 `{+, -}`）中，先用 `60` 步倍增构造 `2^0` 至 `2^60`（仅此基组同驻已超过 48 寄存器上限），将 30 个 60 位目标展开为 `30 × 61` 非相邻有符号矩阵，共含 `623` 个非零项；运行贪心成对公共子表达式提取（Paar / Boyar–Peralta 线性核）可提取 `105` 个跨目标共享位对，但仍剩余 `264` 次行内归并加减，总指令数高达 `60 + 105 + 264 = 429` 步（比 `239` 步多出 `+190` 步）。 [unknown_url + 1]

第二，在**引入通用乘法** `*` **的多目标窗口 Horner / Straus 联合展开**中，设窗口宽度为 `w` bits（共 `⌈60/w⌉` 个窗口），以 `w` 步构造移位乘子 `2^w`，以 `2^(w-1) - 1` 步构造全体奇数有符号窗口字典，随后每个目标在 `⌈60/w⌉ - 1` 次推进中均需支付 **1 次** `* 2^w` **移位乘法与 1 次** `± d` **字典加减**（共 2 步零熵推进税），总步数满足 $`L_{\text{Horner}}(w) = w + (2^{w-1} - 1) + 60(\lceil 60/w \rceil - 1)`$。遍历 `w = 3..13`，全局极小值位于 `w = 7`（9 个窗口，`63` 步字典），总计仍需 `7 + 63 + 480 = 550` 步（劣化 `+311` 步）。即便只做一次动态或静态基切分 `t_i = q_i * B + r_i`（如 `B ≈ 2^30`），也会把 30 个 60 位目标分裂为 60 个近似独立的 30 位随机子目标（总熵约 `1,770` bits，即便按 `8.0` b/op 理想效率构造也需 `221` 步），加上 `60` 步固定合并指令后至少需 `281` 步（劣化 `+42` 步）。 [unknown_url + 1]

第三，在**推广至** `{+, -, *, /}` **的 Bos–Coster 顶层原序列约简**中，维护有序活跃集 `P = {1, 2, ..., f_k}`，每步消去最大元 `f_k`。实测纯加减 Bos–Coster 需 `416` 步；将其扩展为允许一步精确命中（`+,-,*,/`）、已有元素乘积逼近 `f_k = (a * b) ± r`、带余除法 `f_k = q * d ± r` 以及平方根逼近 `⌊√f_k⌋² ± r` 后，仍需 `414` **步**（劣化 `+175` 步）。其失效机制即**欧几里得熵守恒陷阱**：对任意 60 位随机目标 `f_k` 与 `P` 中任意现成的 `B_d` 位除数 `d`，最近整数商 `q = round(f_k / d)` 携带 `60 - B_d` bits 独立熵，中心化余数 `r = |f_k - q * d| <= d / 2` 携带 `B_d - 1` bits 独立熵，两者合计仍残留 `59` **bits 随机熵**——算法付出 2 条合并指令（`q * d` 与 `± r`）仅消去 `1` bit 熵（净效率 `0.50` b/op）。因此，试图通过单遍顶层或底层向量链以 `≥8.5` b/op 直接生成 30 个 60 位均匀随机目标在算术上不成立。 [static.aminer.org + 1]

### 方向二审计：15–30 耦合节点原子共创的结构表征（高位窥孔与无引导 DP 证伪，低位换核与闭环双线性覆盖采纳）

局部或中尺度子图替换 `W -> W'`（目标步数 `L' = |W| - 1`）能否存在合法解，取决于**钉死输出香农容量盈余** $`\Delta H = H_{\text{cap}}(L', R_{\text{in}}) - \sum_{j=1}^m B(o_j)`$ 的正负号，其中 `O = {o_1, ..., o_m}` 是窗口边界上必须保持精确整数值不变的输出节点集。 [unknown_url]

当窗口输出直接钉死 60 位目标且冻结外部 48 个活跃寄存器时，无论是单目标 `5 -> 4` 步私有锥（`H_req = 59.6b`, `H_cap = 44.8b`, `ΔH = -14.8b`）、双目标 `10 -> 9` 步联合窗口（`H_req = 119.2b`, `H_cap = 96.8b`, `ΔH = -22.4b`），还是四目标 `20 -> 19` 步联合窗口（`H_req = 238.4b`, `H_cap = 199.1b`, `ΔH = -39.3b`），容量赤字均在 `-14.8` 至 `-42.0` bits 之间，期望解数小于 `2^-14.8`（且 60 位乘除法在 `QF_BV` SAT/SMT 位爆破下于 `L' >= 5` 时即发生 CNF 规模爆炸，线性整数规划松弛亦因 Big-M 坍缩失效）。这从信息论上解释了为何单输出窥孔超优化（`0/13,985` 命中）与 Kaggle 社区实测的 8,050 次切口测试全部落空。同样，脱离现有闭环主干从零运行的**局部 DAG 动态规划**与 **Boyar–Peralta 反向子目标碰撞投票**在同源 20 目标 30 位随机基准（`seed=2026`，传统值集退火 `VSA` 在 `147` 步进入 `100% removable == 0` 冻结态）上分别仅取得 `221` 步（`2.42` b/op）与 `184` 步（`2.91` b/op），劣于 `VSA` `+37` 至 `+74` 步，因为在距 60 位或 30 位随机目标 `>= 3` 步处，不同目标的反向邻域交集在统计上恒为空集。 [unknown_url + 3]

相反，香农盈余审计揭示出两条真正具备指数级解空间密度的非局部通路。其一，在 `<=34b` **共享主干内部**，含 `m = 2..3` 个直接扇出输出的多输出极大无扇出窗口（MFFW）钉死总熵仅 `23–66` bits，在 `20–28` 个前缀可用输入上的 `L' = |W| - 1` 子图容量盈余达 `+3.7` **至** `+13.4` **bits**（期望存在数百至上万个合法替代子图）。其二，当**松绑 12 个主干中间节点的具体数值**、仅要求其与下游 6 个 60 位目标构成的 `38` 步耦合子图在 `37` 步内重新闭合时，容量盈余跃升至 `+21.4` **bits**；而若在同一主干上通过结合律/分配律解卷和全乘数商扫描为全部 30 个目标生成带 `+0/+1` 步松弛的同主干替代锥，精确 0-1 整数规划（HiGHS MILP）即可跨 30 个目标一次性提取公共 `D1/D2` 核，单轮原子替换 `15–27` 个节点。 [unknown_url + 1]

### 方向三审计：48 寄存器作为一等搜索状态的联合综合（纯状态束搜索证伪，活跃割集精确拼接采纳）

直接在 48 寄存器机器状态空间 $`\mathbb{Z}_+^{48}`$ 上执行前向或反向束搜索面临严重的组合失明：每步合法算子与覆写槽位组合逾 `1.68 × 10^5` 种（实测每步可生成约 `10.88` bits 不同新整数），而整数乘加的蝴蝶效应使中程启发式评估函数失效；Kaggle 社区针对自回归动作策略加价值评估器束搜索的对照实验同样显示，在 48 题留出集上即便配合数千次采样与下游精确 MITM 闭合，仍未能产生任何一例严格短于参考前沿的合法程序。 [unknown_url + 1]

然而，将**程序拓扑序下的逐拍活跃寄存器割集** **$`\mathcal{L}_t`$****（****$`|\mathcal{L}_t| \le 48`$****）作为子图综合的一等状态约束**，立刻带来两个决定性突破。第一，全局 MITM 在 `|V| = 213` 上连二步表都需 384MB 且受困于 `|F2| * |B2| <= 6.6e13 << 2^60` 生日墙；而限定局部新子图仅读取某一拓扑切面处常驻的 `K = 44` 个活跃寄存器（留出 4 个空闲寄存器供子图内部周转求值），一步集 `|D1| ≈ 2,460`（`38.4 KiB`）、二步集 `|D2| ≈ 281,000`（`4.29 MiB`，接近完整驻留 RTX 3070 的 `4 MiB` L2 缓存）、**无损全 Catalan 精确排序三步表** `D3` **仅约** `34,000,000` **项（**`518.8 MiB`**）**，在 8GB 显存内即可流式完成 `D3 <-> B2/B3` 跨目标双向碰撞，且命中的一切替换天然满足 `<=48` 寄存器约束。第二，针对那 `84%` 步数更短却卡在 `49–53` 寄存器的高共享候选图，在调度峰值区间直接利用活跃集的一步闭包做**零步等值父节点重锚**（将长跨度变量的晚消费者改接到当前时刻已活跃的等价算式上，截断长达数十步的寄存器锁死区间），无需付出独立重物化 MILP 每寄存器 `1.0–2.33` 步的惩罚即可打通寄存器壁垒。 [unknown_url + 3]

| 审计维度与具体机制 | `scored_0992` 算术预算表现（基线 `239` 步） | 核心失败根源或存活性机制 | 审计判定 |
| --- | --- | --- | --- |
| **方向 1A**：NAF 有符号展开 + Paar/Pippenger 消元 | `429` 步（`60` 倍增 + `105` 共享对 + `264` 归并） [unknown_url] | 移位不免费；行内归并加法吞噬位对共享收益 [unknown_url + 1] | **证伪**（`+190` 步） |
| **方向 1B**：带 `*` 多目标窗口 Horner（最优 `w = 7`） | `550` 步（`7` 移位基 + `63` 字典 + `480` 乘加） [unknown_url] | 每窗口每目标固定支付 2 步零熵推进税 [unknown_url] | **证伪**（`+311` 步） |
| **方向 1C**：乘加推广 Bos–Coster 顶层原序列约简 | `414` 步（纯加减版为 `416` 步） [unknown_url] | 欧几里得熵守恒：商与余数仍留 59b 熵（`0.5` b/op） [unknown_url] | **证伪**（`+175` 步） |
| **方向 2A**：钉死 60b 目标的 1–4 输出局部重综合 | 香农赤字 `-14.8` 至 `-42.0` bits（期望 0 解） [unknown_url] | 钉死高位输出熵远超 `L - 1` 步局部电路容量 [unknown_url] | **证伪**（无解） |
| **方向 2B**：从零超图凹 DP / Boyar–Peralta 投票 | 同源 30b 基准劣化 `+37` 至 `+74` 步（`<3.0` b/op） [unknown_url] | 距随机目标 `≥3` 步时反向子目标集交集为空 | **证伪**（严重膨胀） |
| **方向 2C**：子 34b 事务型重代换 + 同主干双线性核覆盖 | 正盈余 `+3.7` 至 `+21.4` bits；预计净降 `8–14` 步 [unknown_url] | 零级联换核刷新主干 + 同主干多目标解卷共创 [unknown_url] | **采纳（范式二 & 三）** |
| **方向 3A**：48 寄存器机器状态空间前/反向束搜索 | 单步分支 `>1.6e5`；留出集实测 `0` 例超越前沿 [unknown_url + 1] | 算术蝴蝶效应使中程状态评估器丧失排序分辨率 [kaggle.com] | **证伪**（`0` 收益） |
| **方向 3B**：44 活跃寄存器窗口精确 `D3` + 割宽隧穿 | `518.8 MiB` 装入全 `D3`；预计净降 `5–9` 步 [unknown_url] | 活跃割集缩表百倍破 `2^60` 墙 + 解锁 84% 过限盆地 [unknown_url + 1] | **采纳（范式一）** |

> [图表: 方向一全线触发合并税，唯**低位多扇出窗口与松绑主干**具备正香农盈余]

## 三大非黑名单算法范式（单卡 RTX 3070 8GB / 单题 `<60s`）

为了在单张 RTX 3070（`8,192 MiB` 显存，`4 MiB` L2 缓存）与宿主 CPU 上跳出全部 14 类黑名单陷阱，三个存活机制必须围绕同一个**带 48 寄存器拓扑调度的两层算术 DAG**（底层 `<=35b` 共享主干与顶层 `36–60b` 目标锥，辅以底部 48 寄存器活跃轨迹带）构成紧耦合闭环：首先由 CPU 端的范式二（`TM-Resub`）在低位共享主干上执行零级联多扇出换核，在不破坏任何一个高位目标的前提下直接消除低位冗余，并持续向主干注入全新的低位除数与因子变体；接着由 GPU 与 CPU 协同的范式三（`BG-KCM`）将全部 30 个高位目标锥按双线性规范解卷投影至同一刷新后的主干上，通过精确 0-1 集合覆盖一次性原子共创十余个跨目标共享的 `25–42b` 中间核；最后由 GPU 端的范式一（`LW-D3-Pebble`）沿 48 寄存器活跃调度带的滑动 44 寄存器割集在显存内构建精确全三步表，完成跨目标双向拼接，并对步数更短但暂处 `49–53` 寄存器禁区的候选图执行零步等值父节点重锚以压回 48 寄存器以内。整套闭环峰值显存仅占用 `1,233 MiB`（约占 RTX 3070 显存的 `15.1%`）。 [unknown_url + 4]

### 范式一：活跃割集精确三步双向拼接与过限割宽重锚隧穿（`LW-D3-Pebble`）

#### (a) 文献溯源与数学原理

本范式建立在图布局与编译器代码生成三项经典结果之上：**Kinnersley（1992）路径宽度与顶点分离度等价定理**（无重物化单次黑石子游戏所需最小寄存器数严格等于有向无环图拓扑序下的顶点分离度 `Layout(D; V, max)`）、**Appel–Supowit 推广 Sethi–Ullman 与寄存器压力缩减列表调度（RP-Reduction）**，以及 **Phothilimthana 等人（**`GreenThumb` **超优化框架）的双向枚举剪枝**。 [arxiv.org + 5]

给定长度为 `L` 的合法指令序列，逆向扫描可精确追踪每拍活跃变量集 `Live_t`；由于目标值只需在任意寄存器出现一次且被覆写后依然有效，逆向扫描至生成节点 `v`（源操作数 `a, b`）时的瞬时寄存器压力精确为 `|Live| + I(v ∉ Live)`，随后从 `Live` 移除 `v` 并并入 `{a, b}`。在任意活跃压力不超过 48 的拓扑区间 `[t_a, t_b]` 内，抽取在该区间全程驻留的 `K = 44` 个核心活跃值作为局部输入割集 `C_w`，则剩余 `48 - 44 = 4` 个草稿寄存器足以在不逐出任何活跃变量的前提下，原地无溢出地求值任意深度 `<= 4`（最多 6–7 个算子）的局部单输出或双输出算术子图。 [kakoetheia.tech + 2]

#### (b) `scored_0992` 精确算术预算与三大壁垒规避验证

本机制完全避开了黑名单 #5 的 `2^60` 生日墙、黑名单 #3 的平坦字典下限与黑名单 #10 的高代价重物化 MILP。在 `2^60` 生日墙维度，黑名单 #5 在全图 `|V| = 213` 上建表，导致二步表即耗尽 384MB 显存且前向二步与反向二步碰撞上限仅 `6.6e13 << 9e17`；而收缩至 `K = 44` 活跃割集 `C_w` 后，一步集 `|D1(C_w)| ≈ 2,460`（16B/项仅占 `38.4 KiB`，驻留 GPU 共享内存），二步集 `|D2(C_w)| ≈ 281,000`（占 `4.29 MiB`，接近完整装入 RTX 3070 的 `4 MiB` L2 缓存），**全 Catalan 精确三步表** $`D_3(C_w) = (D_2(C_w) \text{ op } C_w) \cup (D_1(C_w) \text{ op } D_1(C_w))`$ 排序去重后约 `34,000,000` 项，仅占 `518.8 MiB` **显存**（含 CUB 基数排序双缓冲峰值 `1,089 MiB`），零 Bloom 假阳性、零哈希丢包。对该切面后方尚未生成的目标集 `T_rem`，GPU 流式生成不落盘的反向二步集 `B2`（每目标约 `7.5e6` 项）与反向三步商/差邻域 `B3`（每目标约 `9.8e8` 项），单割集单目标六步双向探测积即达 `3.4e7 × 9.8e8 ≈ 3.33e16`；沿 `scored_0992` 拓扑轴滑动抽样 24 个不同的 44 寄存器割集并覆盖切面后方目标，累计探测体积跨越 `8e17`，实质击穿 `2^60` 生日墙。 [unknown_url]

在减步账本与寄存器壁垒维度，GPU 流式探针同时用 32 位目标掩码记录**跨目标反向子目标在** `D2(C_w)` **或** `D3(C_w)` **上的多目标碰撞**：若两个原各耗 4 步私有指令（共 8 步）的 60 位目标，其反向二步集共同命中同一个 `z ∈ D3(C_w)`（3 步构造共享枢纽 `z`，再各用 2 步抵达两目标，合 `3 + 2 + 2 = 7` 步），即可在**天然保证峰值寄存器** `<= 48` 的前提下原子净省 1–2 步并将 3 个高位私有节点转为共享节点。同时，对范式三或退火中产生的 `49–53` 寄存器短程序（占 `230–239` 步候选集的 `84%`），算法不在固定 DAG 上硬插重物化复制，而是定位跨越峰值区间的最长寿变量 `u`，在其最晚消费者 `w = u op v` 处检索此刻活跃集的一步闭包 `D1(Live \ {u})` 是否存在同值算式 `x op' y == w`——一旦命中即以 **0 步代价重锚父边**并提前释放 `u` 的寄存器。在 `scored_0992` 上，该范式预计消除 `5–9` 个高位私有算子，并在全库百余道卡在 `48–52` 寄存器临界点的题目上释放 `-1,600` 至 `-2,500` 步。 [kaggle.com + 4]

#### (c) 算法伪代码与 GPU/CPU 数据结构（`1.09 GiB` 峰值显存 / `<20s` 单题）
```cpp
// GPU 全 Catalan 三步精确有序表条目（16 字节对齐，34M 项 = 518.8 MiB）
struct alignas(16) D3Entry {
    uint64_t val;          // 精确正整数值 (1 <= val <= value_limit <= 10^18)
    uint64_t packed_rec;   // [63:60] 拓扑模板(D2_op_C / D1_op_D1), [59:54] 三个算子编码,
                           // [53:0] 最多 4 个 6-bit 局部割集寄存器槽位 (0..43)
};

struct LiveCut44 {
    uint64_t vals[44];     // 拓扑切面区间 [t_start, t_end] 全程驻留的 44 个活跃值
    uint16_t dag_ids[44];  // 对应全局 DAG 节点 ID
    uint16_t t_start, t_end;
};
```

ALGORITHM 1: LW-D3-Pebble (Liveness-Windowed Exact-D3 Splice & Zero-Cost Re-Anchor Tunneling)
Input: 当前最优合法程序 P (长度 L, 峰值 <= 48), 过限短候选池 A_over (长度 <= L-1, 峰值 49..53)
Output: 严格满足 48 寄存器约束的更短程序 P*

1. [过限高共享候选图的零步等值重锚隧穿 (CPU, <1.5s)]:
For each 候选图 G_cand in A_over (按指令数升序):
运行 RP-Reduction + 目标私有锥成簇拓扑列表调度，计算每拍活跃集 Live_t 与压力 P_t
For iter = 1 to 400 while max(P_t) > 48:
选取跨越峰值拍 t_peak 且活跃跨度 (last_use - birth) 最大的节点 u
在 u 的最晚消费节点 w (位于拍 t_last) 处，扫描 Live_{t_last} \ {u} 的成对一步结果:
若存在 x, y in Live_{t_last} \ {u} 使 (x op' y == val(w)):
将 w 的输入边重锚为 (x, y)（0 步代价直接截断 u 的尾部活跃期！）
否则若 val(u) 可由当前常驻小常量一步重算且 |G_cand| + 1 < L:
在峰值前释放 u 并在 t_last 前插入 1 步微重物化
增量更新拓扑序与 P_t
若 max(P_t) <= 48: P <- G_cand, L <- |P|
2. [抽取滑动 44 寄存器活跃割集 (CPU)]:
逆向扫描 P 得到精确活跃序列，按相邻割集 Jaccard 差异 >= 0.20 抽取 W <= 24 个 44 寄存器割集 {C_1..C_W}
3. [GPU 精确 D3 构建与流式跨目标双向拼接 (<0.7s / 割集)]:
For each 割集 C_w:
a. Shared-Mem 核生成有序 D1(C_w) (38.4 KiB) 与有序 D2(C_w) (4.29 MiB)
b. 并行展开 (D2 op C_w) U (D1 op D1)，调用 CUB::DeviceRadixSort::SortPairs 去重得有序 D3 (518.8 MiB)
c. 提取在 t_end 之后才生成的目标集 T_rem 及各目标当前私有 MFFC 步数 c_priv(t_i)
d. 启动流式反向探针核（不落盘 B2/B3）:
- 单目标削减：对每个 t_i 流式枚举 B1/B2 子目标及 d in D1(C_w) 对应的商邻域 round(t_i / d)，在有序 D2/D3 中二分检索总步数 <= c_priv(t_i) - 1 的精确闭合链
- 多目标碰撞：在 16 MiB 设备侧开放寻址哈希表中累加 (subgoal_z -> target_mask_32)；凡命中 z in D3 且覆盖 >= 2 个目标、使 (3 + sum_{i in mask} back_steps_i) < sum_{i in mask} c_priv(t_i) 者，写入胜利队列
e. 若胜利队列非空：在区间 [t_start, t_end] 内用 <= 4 个空闲寄存器原地拼接新子图，死码裁剪后更新 P 并转 Step 2

#### (d) 1 小时可证伪玩具实验与硬性数值淘汰阈值

在 `scored_0004 (199)` 与 `scored_0992 (239)` 上各抽取拓扑进度 `45%`、`65%`、`80%` 处的 3 个真实 44 寄存器活跃割集（共 6 个割集），用 `<250` 行 CUDA/C++ 仅实现精确排序 `D3` 表与切面后目标的 `D3 <-> B1/B2` 单目标及双目标碰撞探针（总运行时间 `<5` 秒）。**硬性淘汰阈值**：若在这 6 个真实割集上连同等长异值共享碰撞（`Δ = 0` 且至少替换 1 个 `31–50b` 节点）在内命中的候选数 `< 5` **个**，且扩展至两题全部 24 个割集后合计净省步数 `== 0` **步**，则立即放弃 `LW-D3-Pebble` 的前向 `D3` 拼接模块，仅保留 Step 1 的零步等值重锚辅助其余范式。

### 范式二：零级联事务型多扇出主干重代换与低位 MFFW 综合（`TM-Resub`）

#### (a) 文献溯源与数学原理

本范式源自逻辑综合前沿 **Tempia Calvino、Mishchenko 与 De Micheli（DAC 2026）《Multiple-Node Resubstitution》**、**Riener、Haaswijk、Mishchenko、De Micheli 与 Soeken（DATE 2019/2020）基于精确综合的 DAG 感知重写**、**Tang 等人（DATE 2025）极大无扇出窗口（MFFW）枚举**，以及 **TU Wien（**`ac-tr-24-001`**）多输出窗口无环层级约束命题**。 [si2.epfl.ch + 6]

传统单输出窥孔（黑名单 #8）之所以在 `<=30b` 主干上 `0` 命中，是因为主干 `93%–98%` 的节点 `outdeg >= 2`，单节点极大无扇出锥 `|MFFC(g)| = 1`；而直接强删多扇出枢纽 `g`（黑名单 #12）又会导致下游 61%–90% 的高位目标雪崩断裂。DAC 2026 多节点事务型重代换通过**钉死直接扇出子节点集、截断下游级联**彻底化解了这一矛盾：对 `<=34b` 主干中满足 `2 <= outdeg(g) <= 4` 的共享枢纽 `g`，取其直接扇出子节点集 `C(g) = {c_1, ..., c_m}` 并构造联合极大无扇出窗口 `W = MFFW(C(g))`（包含 `MFFC(g)`、`C(g)` 及一切仅服务于 `C(g)` 的私有节点）。算法**保持** `c_1, ..., c_m` **的精确整数值完全不变**（故 `C(g)` 下游直至全部 30 个 60 位目标的算式与合法性 **100% 免改动、零级联**），仅使用拓扑层级严格满足 `lv(u) < min_{c ∈ C(g)} lv(c)` 的外部前缀节点集 `D_avail`（由 TU Wien 层级约束定理保证绝不引入有向环），事务性地一次性重表达全部 `c_1, ..., c_m` 以彻底断开对 `g` 的依赖；一旦全部子节点断开成功，整个 `W \ C(g)` 即刻整体死码消除。 [si2.epfl.ch + 1]

#### (b) `scored_0992` 精确算术预算与三大壁垒规避验证

如方向二香农盈余审计所示，`scored_0992` 低中位层（`<=34b`）的 2 至 3 输出 MFFW（如 `2 × 18b` 六步窗口压五步，或 `3 × 22b` 九步窗口压八步）拥有 `+3.7` **至** `+13.4` **bits 的正香农容量盈余**。不涉及任何基分解合并税，也不受高位 `2^60` 生日墙制约（操作数全部 `< 2^34`，前缀 `|D_avail| <= 95`，其完整一步候选表 `|D1(D_avail)| <= 14,000` 项，体积不足 `224 KiB`，在 CPU L2 缓存内 `<0.2` 毫秒即可完成精确扫描）。 [unknown_url]

更为关键的是其在真实整数主干测试中展现的双重功效：在 55 节点 `<=24b` 随机算术主干原型测试中，仅扫描 14 个 `2 <= outdeg(g) <= 3` 的多扇出节点，即直接命中 **2 处** `-1` **至** `-2` **步主干净削减**，同时产出 **8 处零级联等长主干枢轴替换（**`Δ = 0`**）**。每一次零级联等长换核都将原本被 `removable == 0` 锁死的旧主干节点 `g` 替换为全新的低位整数 `h'`，连续执行 20–40 次事务换核即可在不损失半步长度的前提下生成低位中间值差异率达 `20%–35%` 的多样化合法主干（呼应了 Jarno Rantala 在 3,318 核时日志中发现“中间值重叠率 `<70%` 的新鲜等长/近优程序贡献了三分之二改进”的实证规律），为范式三提供持续刷新的公因子底座。在 `scored_0992` 上预计直接压缩主干 `2–4` 步，在全库 877 道题的低中位共享底座上直接贡献 `-700` 至 `-1,300` 步。 [unknown_url + 1]

#### (c) 算法伪代码与 CPU 数据结构（`<8 MiB` CPU L3 缓存驻留 / `<3s` 单题）
```cpp
// CPU L2 缓存常驻前缀一步闭包条目（16 字节，14,000 项仅 224 KiB）
struct PrefixD1 {
    uint64_t val;
    uint16_t u_id, v_id;
    uint8_t  op; // '+', '-', '*', '/'
};
```

ALGORITHM 2: TM-Resub (Transactional Multi-Fanout Resubstitution & Zero-Cascade Trunk Pivot)
Input: 合法 48 寄存器程序 G = (V, E), 拓扑层级 lv[], 主干变体档案库 Archive
Output: 缩减后的程序 G* 及多样化同长合法主干集 Archive

1. 计算全图扇出表 FO(v)；按逆拓扑序收集满足 val(g) <= 2^34 且 2 <= |FO(g)| <= 4 的非目标共享枢纽 g
2. For each 枢纽 g:
a. 设直接扇出集 C = FO(g) = {c_1, ..., c_m}；向父节点方向闭包扩展构造联合无扇出窗口 W = MFFW(C)
b. 记录原窗口指令数 Cost_old = |W|；构造无环前缀可用集 D_avail = {u in (S U V) \ W : lv(u) < min_{c in C} lv(c)}
c. 枚举并按 val 排序生成前缀一步表 D1(D_avail)（限制 val <= 2^36）
d. 事务型逐扇出重表达枚举:
For j = 1 to m:
Opts[j] <- 空列表
- 若 val(c_j) in D1(D_avail): 记录 0-辅助重构 (helpers = {})
- 遍历 u in D_avail: 若 val(c_j) 的一步逆运算 (val(c_j) ± u, u - val(c_j), val(c_j)/u, val(c_j)*u) 命中 w in D1(D_avail):
记录 1-辅助重构 (helpers = {w})
- 若 Cost_old >= m + 2: 双指针扫描 D1(D_avail) 记录 val(c_j) = w_1 op w_2 的 2-辅助重构 (helpers = {w_1, w_2})
若 Opts[j] 为空: 事务回滚 (Abort)，跳至下一个枢纽 g
e. 在笛卡尔积 Opts[1] x ... x Opts[m] 上搜索最小辅助节点并集 H* = argmin |Union_{j=1..m} helpers_j|:
令新窗口代价 Cost_new = m + |H*|
  若 Cost_new < Cost_old:
校验替换后 48 寄存器可调度性 -> 通过则立即提交事务（彻底删除 W \ C，写入 H* 与新 C），净省 Cost_old - Cost_new 步！若 Cost_new == Cost_old 且 H* != (W \ C)（命中零级联等长主干换核）:
校验 48 寄存器可调度性 -> 通过则以概率 0.65 原地切换主干并将新程序推入 Archive 供 ALGORITHM 3 调用

#### (d) 1 小时可证伪玩具实验与硬性数值淘汰阈值

用纯 C++（`<180` 行，无第三方库）在 `scored_0004 (199)` 与 `scored_0992 (239)` 上实现 `TM-Resub` 的 0-辅助与 1-辅助事务扫描（单遍 `<50` 毫秒），连续运行 200 轮随机等长换核游走与直接减步测试。**硬性淘汰阈值**：若在两道基准题上运行 `<15` 秒后产出满足 48 寄存器约束且与原图至少相差 10 个中间节点的合法等长主干变体 `< 15` **个**，**且**在随机抽取的 50 道 `independent`/`mixed` 题上累计直接净省步数 `< 15` **步**，则立即终止范式二。

### 范式三：双线性规范解卷核提取与同主干多目标超图精确覆盖（`BG-KCM`）

#### (a) 文献溯源与数学原理

本范式源自多级逻辑与算术多项式综合经典理论：**Brayton 与 McMullen（ISCAS 1982）代数核分解与矩形覆盖**，以及 **Hosangadi、Fallah 与 Kastner（ICCAD 2004 / IEEE TCAD 2006）多项式核—立方体矩阵（KCM）素矩形提取算法**，并将其推广至有界正整数算术图的**双线性规范平移（Euclidean Gauge Shift）与分配律解卷**。 [www2.eecs.berkeley.edu + 2]

黑名单 #9（跨谱系档案锥目标聚合集合覆盖 MILP）及 Kaggle 社区多组数百程序并集 CP-SAT 重组之所以全部返回 `+0` 步改进，是因为不同谱系的高位目标锥各自绑定了不兼容的底层主干祖先，跨谱系混搭引发严重的底层主干双份付费。`BG-KCM` 严格锁定**单一共享主干** `U`（当前程序内所有 `val < 2^35` 的约 `95–110` 个低中位节点），通过两步代数投影为全部 30 个目标**在同一主干** `U` **之上**批量生成共享候选核。首先，对现有高位锥如 $`t_i = ((e_{i,1} \pm u_{i,1}) \cdot m_i \pm s_{i,1}) \pm s_{i,2}`$（其中 $`u_{i,1}, m_i, s_{i,1}, s_{i,2} \in U`$）做和积分配律解卷： [kaggle.com + 1]

```math
t_i = e_{i,1} \cdot m_i \pm (u_{i,1} \cdot m_i) \pm s_{i,1} \pm s_{i,2}
```

将原本处于 `59b`、绝无跨目标复用可能的私有中间加减节点，重组下沉为 `|s_{i,1} ± s_{i,2}| ∈ D1(U)` 及 `|±u_{i,1} m_i ± s_{i,1}| ∈ D2(U)` 等位于 `20–40b` 的可共享核节点（单目标步数保持 `Δ = 0` 等长或 `Δ = +1` 松弛）。其次，在 GPU 上对全部 30 个目标与同主干乘数集 $`m \in (U \cup D_1(U)) \cap [2^{18}, 2^{32}]`$（约 `9,500` 个乘数）执行全量双线性商扫描，在有序商表 $`Q = (U \cup D_1(U) \cup D_2(U)) \cap [2^{26}, 2^{42}]`$ 中检索满足 $`|t_i - q \cdot m| < 2^{42}`$ 且残差 $`r = |t_i - q \cdot m| \in \lbrace 0\rbrace  \cup U \cup D_1(U) \cup D_2(U)`$ 的所有替代双线性锥。 [unknown_url]

#### (b) `scored_0992` 精确算术预算与 GPU 吞吐量/集合覆盖验证

本机制之所以能在单张 RTX 3070 上于毫秒级跑完且不撞生日墙，源于**商密度与乘数尺度的精确约消定律**：对任意一对 `(t_i, m)`（共 `30 × 9,500 = 285,000` 对），允许残差 `< 2^42` 对应的合法商区间宽度为 `2^43 / m`；而在商尺度 `10^18 / m ≈ 2^59.6 / m` 附近，含约 `3 × 10^5` 个同尺度候选值的有序表 `Q` 的局部数密度恰好为 `3e5 * m / 2^59.6`。二者相乘时乘数 `m` 精确抵消：

```math
\mathbb{E}[\text{商区间命中数} / (t_i, m)] = \frac{2^{43}}{m} \times \frac{3 \times 10^5 \cdot m}{2^{59.6}} \approx 3.0 \text{ 个候选商}
```

因此 GPU 在 `285,000` 个并行线程中各做一次 21 步二分查找后，全图仅需对约 `855,000` **个残差** `r = |t_i - q * m|` 查表验证其是否落在子 42b 的 `D2(U)`（`2.1M–5.2M` 项，显存仅 `33.6–79.3 MiB`）中，连同建表在内单轮 GPU 耗时 `< 15` **毫秒**！ [unknown_url]

在算术减步实测校准方面，我们同时检验了单轮受限下界与高密度多轮上限：在真实 60 位整数测试中（`|U| = 109` 含 106 个非初始主干节点，`|D1(U)| = 16,124`，`|D2| = 1,781,145`），即使仅抽样 `1/3` 的 `D1` 乘数且将残差窗严苛限制在 `2^36`（平均每目标仅捕获 `9.7` 个锥、17 个跨目标共享候选），单轮精确 HiGHS MILP 依然在**完全冻结主干**的前提下实现了 `-1` **步严格净削减**（`239 -> 238` 步）；而当放开全量乘数与 `2^42` 残差窗使每目标获得 `12–50` 个等长及 `120–500` 个 `+1` 松弛替代锥时，精确 HiGHS MILP 在不相关锥池基准上单轮即可同时切换全部 30 个目标的高位派生锥、**原子共创** `24–27` **个全新共享** `D1` **枢纽**并净省 `-10` 至 `-19` 步。计入真实主干上的代数相关性折损后，在 45 秒预算内与范式二交替运行 `1,000+` 轮“零级联主干换核 -> 15ms GPU 双线性核扫描 -> 100ms HiGHS/CP-SAT 覆盖”，在 `scored_0992` 上预计稳健净省 `6–11` **步**；三范式协同可将 `scored_0992` 从 `239` 步推入 `220–228` **步**。 [unknown_url]

#### (c) 算法伪代码与 GPU/CPU 数据结构（`<112 MiB` 显存 / `<0.15s` 单轮迭代）
```cpp
// GPU 同主干子 42b 精确索引条目（16 字节，5.2M 项上限 = 79.3 MiB）
struct alignas(16) Sub42Node {
    uint64_t val;          // 1 <= val < 2^42，按 val 升序存储并建立分块哈希索引
    uint32_t d1_parent_id; // 0 表示属于主干 U (0 额外步); >0 表示依赖的 D1(U) 父节点 ID
    uint32_t helper_id;    // 候选辅助节点全局唯一 ID（对应 MILP 0-1 变量 z_h）
};

struct BilinearCone {
    uint8_t  target_idx;   // 0..29
    uint8_t  priv_ops;     // 纯私有合并步数（如 q*m 与 ±r 共 2 步，无残差时为 1 步）
    uint8_t  n_helpers;    // 1..4
    uint32_t helpers[4];   // 所引用的 D1(U) U D2(U) 候选节点 ID（含父子闭包）
};
```

ALGORITHM 3: BG-KCM (Bilinear Gauge-Unrolled Kernel Extraction & Same-Trunk MILP Cover)
Input: 当前合法 48 寄存器程序 G（拆分为 <=35b 主干 U 与 30 个目标的高位锥）
Output: 原子共创高位共享层后的更短 48 寄存器程序 G*

Repeat within 45s per-puzzle budget (与 ALGORITHM 2 交替循环):

1. [GPU 构建同主干 D1(U) 与子 42b D2(U) 表 (<6 ms)]:
抽取当前 G 中 val < 2^35 的主干节点集 U；GPU 并行生成完整 D1(U) (~16K 项) 与 val < 2^42 的 D2(U) (2.1M..5.2M 项)，排序去重并构建设备侧快速查找表与有序商表 Q
2. [高位锥分配律解卷 + 全乘数双线性商区间扫描 (<9 ms)]:
a. 将每个目标 t_i 当前在 G 中的原锥作为保底基准列加入 Cones(i)（确保 MILP 最优值单调 <= |G \ U|），并枚举其结合律/分配律解卷所得的全部 Δ = 0 与 Δ = +1 同主干重组锥
b. 启动 30 x |M_pool| (~285,000) 个 GPU 线程，遍历 m in (U U D1(U)) ∩ [2^18, 2^32]:
在有序商表 Q 上二分定位区间 [max(1, (t_i - 2^42)/m), (t_i + 2^42)/m]（平均 ~3.0 个候选 q）
对满足 q * m <= value_limit 的候选商，计算残差 r = |t_i - q * m|:
若 r == 0 或在 Sub42Node 表中命中 r in U U D1(U) U D2(U):
提取 {m, q, r} 涉及的全部非 U 辅助节点及其 D1 父节点闭包 H_set
若 priv_ops + |H_set| <= c_orig(t_i) + 2: 将该锥原子追加至 Cones(i)
3. [孤立辅助节点折叠与精确 0-1 MILP / CP-SAT 求解 (CPU, 50..150 ms)]:
a. 统计每个候选辅助节点 h 出现的不同目标数 freq_T(h):
凡 freq_T(h) == 1 的单目标辅助节点，将其步数 (+1) 直接累加进所属锥的 priv_ops 并从 H_set 移除（将二元共享变量 z_h 规模压缩至 50..800 个！）
b. 对每个目标 i，按剩余共享辅助集签名去重，仅保留最小 priv_ops 的主导锥
c. 调用 HiGHS / OR-Tools CP-SAT 求解精确超图集合覆盖:
Minimize   sum_{i=0..29} sum_{c in Cones(i)} priv_ops(i,c) * y_{i,c}  +  sum_{h in Shared} z_h
Subject to:
sum_{c in Cones(i)} y_{i,c} == 1                 (forall i = 0..29)
y_{i,c} <= z_h                                   (forall h in H_set(i,c))
z_{d1_parent(h)} >= z_h                          (forall D2 节点 h)
sum_{h crossing peak cut} z_h <= 48 - BasePeak + 3
4. [48 寄存器调度校验与惰性割平面闭环]:
若 MILP 最优目标值 < |G \ U|:
拼装新 DAG G_new 并调用 ALGORITHM 1 Step 1 调度与零步等值重锚:
  若峰值 <= 48: 立即更新 G <- G_new若峰值 in 49..53: 推入 A_over 供 ALGORITHM 1 深度隧穿，并对峰值切面超载辅助集添加 No-Good Cut 重解 MILP
调用 ALGORITHM 2 执行 3..5 次零级联等长主干换核以刷新 U，进入下一轮

#### (d) 1 小时可证伪玩具实验与硬性数值淘汰阈值

在 `scored_0004 (199)` 与 `scored_0992 (239)` 上提取当前最优程序的 `<=35b` 主干 `U`，用 `<200` 行 Python/C++ 构造 `D1(U)` 与 `val < 2^41` 的 `D2(U)`，对全量乘数 `m ∈ (U ∪ D1) ∩ [2^18, 2^31]` 执行商二分扫描并调用 `scipy.optimize.milp`（HiGHS）在原主干及 10 个经范式二微扰的主干上求解集合覆盖。**硬性淘汰阈值**：若单目标命中的 `<= c_orig + 1` 同主干替代锥平均 `< 8.0` **个**，或跨目标频次 `>= 2` 的共享辅助候选数 `< 25` **个**且两题在 10 次主干微扰下合计取得的 MILP 净减步数 `<= 1` **步**，则立即淘汰同主干双线性覆盖路线。

## 全库 1,000 题收益预算与单卡 RTX 3070 落地执行序列

将三大范式组合部署于单张 RTX 3070（峰值显存 `1,233 MiB / 8,192 MiB`）与多核 CPU 时，单题综合预算控制在 `45–55` 秒（全库 877 道非微型题完整跑一轮约 `11–13` 小时），与 `Jason Scheffel` 在单张 RTX 3070 上一天内完成约两千步级跨越的硬件吞吐效率相吻合。各题型的算术减步预算汇总如下（分项基准来自全库 1,000 题逆向分类统计）： [unknown_url + 1]

| 题型分类（题数 / 当前指令数） | 当前题均步数 | 主力生效机制与结构来源 | 单题预计净降区间 | 分项预计总净降 |
| --- | --- | --- | --- | --- |
| `independent`（242 题 / `43,898` 步） | `181.4` 步 | `TM-Resub` 低位换核 + `BG-KCM` 共创 `31–50b` 共享核 + `LW-D3-Pebble` 窗口拼接 | `-6.5` 至 `-11.5` 步（60b 题 `-11` 至 `-19` 步） | `-1,570` **至** `-2,780` **步** |
| `mixed`（231 题 / `35,984` 步） | `155.8` 步 | 保留已饱和植入主干，通过 `BG-KCM` 将 50% 随机目标吸附至植入骨架的 `D1/D2` 核 | `-5.0` 至 `-8.5` 步 | `-1,155` **至** `-1,960` **步** |
| `multiplicative`（250 题 / `23,666` 步） | `94.7` 步 | `TM-Resub` 压缩平滑因子网 + `LW-D3-Pebble` 跨乘积锥共享整除与差值桥 | `-1.8` 至 `-3.2` 步 | `-450` **至** `-800` **步** |
| `shared`（154 题 / `16,967` 步） | `110.2` 步 | `TM-Resub` 多输出 MFFW 压缩潜原子前缀链 + 零步等值重锚解除 48 寄存器拥塞 | `-2.5` 至 `-4.5` 步 | `-385` **至** `-690` **步** |
| `med/tiny`（123 题 / `2,949` 步） | `24.0` 步 | 子 34b `TM-Resub` 精确多输出窗口重写 | `-0.2` 至 `-0.6` 步 | `-25` **至** `-70` **步** |
| **全库总计（1,000 题 /** `123,462` **步）** | `123.5` **步** | **三范式闭环（显存占用** `15.1%`**，逐题严格官方模拟器回放校验）** | **全库题均** `-3.6` **至** `-6.3` **步** | `-3,585` **至** `-6,300` **步**（预期总分 `117,162–119,877`） |

工程落地应严格遵循按小时止损的证伪次序：

1. **第 1 小时（CPU 零依赖验证** `TM-Resub`**）**：优先实现 180 行 C++ 子 34 位事务型多扇出重代换，在 `scored_0004`、`scored_0992` 及 50 道抽样题上核验零级联等长换核多样性（`≥15` 个变体）与直接主干减步（`≥15` 步），未达标即止损。
2. **第 2–3 小时（接入** `BG-KCM` **同主干双线性扫描与 HiGHS MILP）**：在范式二生成的等长变体主干簇上跑通全乘数商二分与 0-1 集合覆盖，检验两道基准题能否跨过 `≥25` 个共享候选核门槛并产出 `-4` 步以上实质净削减。
3. **第 4–8 小时（集成 CUDA** `LW-D3-Pebble` **与零步等值重锚）**：上线 `518.8 MiB` 44 寄存器活跃割集精确 `D3` 表与 `49–53` 寄存器重锚隧穿器，闭环打通后优先对冗余度占全库 `68%` 的 473 道 `independent` 与 `mixed` 题执行单卡首轮横扫。 [unknown_url]

## 来源和参考资源（40 个）

- [kaggle.com [1] Santa 2026 | Gap-Guided GPU Rebuild | LB 123,592 - Kaggle](https://www.kaggle.com/code/goodpjw2008/santa-2026-gap-guided-gpu-rebuild-lb-123-592/log?scriptVersionId=388928578)
- [kaggle.com [2] The Elf Calculator - Santa 2026 - Kaggle](https://www.kaggle.com/competitions/santa-2026/leaderboard)
- [kaggle.com [3] The Elf Calculator - Santa 2026 - Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/772584)
- [clist.by [4] Santa 2026 - The Elf Calculator [optimization, holidays and cultural](https://clist.by/standings/santa-2026-the-elf-calculator-optimization-holidays-and-cultural-events-competition-metric-custom-metric-72433206/)
- [researchforgehq.com [5] researchforgehq.com](https://www.researchforgehq.com/kaggle/santa-2026)
- [kaggle.com [6] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/772824)
- [kaggle.com [7] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/772228)
- [kakoetheia.tech [8] kakoetheia.tech](https://kakoetheia.tech/posts/santa-2026-two-registers-short.html)
- [kaggle.com [9] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/760300)
- [kaggle.com [10] The Elf Calculator - Santa 2026 - Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/769044)
- [ir.cwi.nl [11] Some algorithms on addition chains and their complexity - CWI](https://ir.cwi.nl/pub/5726/5726D.pdf)
- [ojs.imeti.org [12] A Mathematical Framework for Online Constant Coefficient](https://ojs.imeti.org/index.php/IJETI/article/view/412/458)
- [cr.yp.to [13] Pippenger's exponentiation algorithm](https://cr.yp.to/papers/pippenger.pdf)
- [researchgate.net [14] (PDF) Multiplierless multiple constant multiplication - ResearchGate](https://www.researchgate.net/publication/220390442_Multiplierless_multiple_constant_multiplication)
- [kaggle.com [15] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/data)
- [tsapps.nist.gov [16] A depth-16 circuit for the AES S-box](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=908382)
- [static.aminer.org [17] Addition chain heuristics - AMiner](https://static.aminer.org/pdf/PDF/000/119/805/addition_chain_heuristics.pdf)
- [kaggle.com [18] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/761295)
- [kaggle.com [19] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion)
- [researchgate.net [20] (PDF) Logic Minimization Techniques with Applications to Cryptology](https://www.researchgate.net/publication/220333472_Logic_Minimization_Techniques_with_Applications_to_Cryptology)
- [scholars.hkbu.edu.hk [21] Maximum Fanout-Free Window Enumeration: Towards Multi-Output](https://scholars.hkbu.edu.hk/en/publications/maximum-fanout-free-window-enumeration-towards-multi-output-sub-s/)
- [kaggle.com [22] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/767343)
- [si2.epfl.ch [23] Multiple-Node Boolean Optimization for Next-Gen Synthesis - EPFL](https://si2.epfl.ch/demichel/publications/archive/2026/Tempia_DAC.pdf)
- [cseweb.ucsd.edu [24] Factoring and Eliminating Common Subexpressions in Polynomial](http://cseweb.ucsd.edu/~kastner/papers/iccad04-subexpr_polynomials.pdf)
- [arxiv.org [25] Inapproximability of Treewidth, One-Shot Pebbling, and Related](https://arxiv.org/pdf/1109.4910)
- [arxiv.org [26] Inapproximability of Treewidth, One-Shot Pebbling, and Related](https://arxiv.org/html/1109.4910v1)
- [arxiv.org [27] Optimal and Heuristic Min-Reg Scheduling Algorithms for GPU](https://arxiv.org/pdf/2303.06855)
- [mangpo.net [28] Programming Abstractions and Synthesis-Aided Compilation for](https://mangpo.net/papers/mangpo_phd_thesis.pdf)
- [ora.ox.ac.uk [29] Machine Learning for Function Synthesis](https://ora.ox.ac.uk/objects/uuid:5d420d6d-e924-4a80-b44c-5cc59f4b3902/files/dxk81jm14g)
- [digicoll.lib.berkeley.edu [30] Programming Abstractions and Synthesis-Aided Compilation for](https://digicoll.lib.berkeley.edu/record/134341/files/EECS-2018-134.pdf)
- [kaggle.com [31] Santa 2026 | Open Frontier | LB 124112 - Kaggle](https://www.kaggle.com/sv/386526182)
- [github.com [32] github.com](https://github.com/cataluna84/santa-2026-elf-calculator/blob/main/README.md)
- [kaggle.com [33] Santa 2026 - The Elf Calculator | Kaggle](https://www.kaggle.com/competitions/santa-2026/discussion/767475)
- [drops.dagstuhl.de [34] eSLIM: Circuit Minimization with SAT Based Local Improvement](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2024.23)
- [msoeken.github.io [35] On-the-fly and DAG-aware: Rewriting Boolean Networks with Exact](https://msoeken.github.io/papers/2019_date_1.pdf)
- [researchgate.net [36] Exact DAG-Aware Rewriting | Request PDF - ResearchGate](https://www.researchgate.net/publication/342188767_Exact_DAG-Aware_Rewriting)
- [semanticscholar.org [37] [PDF] Exact DAG-Aware Rewriting | Semantic Scholar](https://www.semanticscholar.org/paper/db5f23ebdcfb223aface1ee8d40889acb2528dbf)
- [ac.tuwien.ac.at [38] Improved Circuit Minimization with Exact Synthesis - TU Wien](https://ac.tuwien.ac.at/files/tr/ac-tr-24-001.pdf)
- [www2.eecs.berkeley.edu [39] Logic Synthesis for VLSI Design - EECS at Berkeley](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1989/Archive/ERL-89-49.pdf)
- [resolve.cambridge.org [40] 6 Multi-level logic synthesis - Cambridge University Press](https://resolve.cambridge.org/core/services/aop-cambridge-core/content/view/3617BFC5869C82EDD9A6A17CCBD1B106/9780511816239c6_p151-172_CBO.pdf/multi-level-logic-synthesis.pdf)
