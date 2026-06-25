# Slotted Aloha 中 PAoI 优化的理论推导复现

论文题目：Peak Age of Information Optimization of Slotted Aloha: FCFS Versus LCFS

## 1. 系统模型与基本假设

考虑一个时隙 Aloha 网络，系统中有 \(n\) 个传感器节点和一个公共接收端。所有节点时隙同步，每次传输占用一个时隙。信道采用经典碰撞模型：若某一时隙中只有一个节点发送，则该分组成功；若两个及以上节点同时发送，则全部碰撞失败。

每个节点只有一个单位缓存。每个时隙开始时，节点以概率 \(\lambda\in(0,1]\) 产生一个新状态更新分组；若缓存非空，节点以概率 \(q\in(0,1]\) 接入信道。本文比较两种服务规则：

\[
\text{FCFS: 缓存满时新到分组被丢弃；}
\]

\[
\text{LCFS: 缓存满时新到分组替换原 HoL 分组。}
\]

记单节点到达率为 \(\lambda\)，聚合到达率为

\[
\hat{\lambda}=n\lambda.
\]

记 \(p_t\) 为第 \(t\) 个时隙 HoL 分组在发送时能够成功的概率。若

\[
\lim_{t\to\infty}p_t=p
\]

存在，则称系统进入稳态。由 HoL 分组马尔可夫链的稳态分析可得，节点缓存非空的负载概率可写为

\[
\rho=\frac{\lambda}{\lambda+pq}.
\]

于是某一其他节点在同一时隙发送的概率约为 \(\rho q\)。在大规模对称网络中，标记节点的成功概率近似为

\[
p=\left(1-\rho q\right)^{n-1}\approx
\exp(-n\rho q).
\]

代入 \(\rho=\lambda/(\lambda+pq)\)，得到论文使用的固定点方程

\[
\boxed{
p=\exp\left(-\frac{n\lambda q}{\lambda+pq}\right)
}
\tag{1}
\]

该方程可能有一个或两个非零根。若有两个稳态点，记较大的根为期望稳态 \(p_L\)，较小的根为非期望稳态 \(p_A\)，且 \(p_L>p_A\)。系统的双稳态区域为

\[
B=\{(n,q,\lambda)\mid nq>4,\ \lambda_1<\lambda<\lambda_2\},
\]

其中边界由固定点方程的切点条件得到：

\[
\boxed{
\begin{aligned}
\lambda_1
&=\frac{2}{n}\left(1-\frac{2}{nq}-\sqrt{1-\frac{4}{nq}}\right)
\exp\left(\frac{2}{1-\sqrt{1-\frac{4}{nq}}}\right),\\
\lambda_2
&=\frac{2}{n}\left(1-\frac{2}{nq}+\sqrt{1-\frac{4}{nq}}\right)
\exp\left(\frac{2}{1+\sqrt{1-\frac{4}{nq}}}\right).
\end{aligned}
}
\tag{2}
\]

若参数不在 \(B\) 中，则系统处于单稳态区域 \(M=\bar B\)，只有期望稳态 \(p_L\)。

## 2. PAoI 的定义

设第 \(k\) 个成功接收的信息分组称为第 \(k\) 个 informative packet。AoI 在时间上随时隙线性增加，当接收端成功收到一个更新后，AoI 降为该分组的系统时间。

记第 \(k\) 个成功分组的峰值年龄为 \(A_k\)，平均峰值年龄为

\[
A=\lim_{N\to\infty}\frac{1}{N}\sum_{k=1}^{N}A_k.
\]

定义三个随机量：

\[
D_k:\ \text{从缓存为空后的第一个分组到达，到该 informative packet 成功发送的接入时延；}
\]

\[
W_k:\ \text{第 }k-1\text{ 个成功分组离开后，到下一个分组到达前的空闲期；}
\]

\[
T_k:\ \text{LCFS 下最终成功发送的那个最新分组的服务时间。}
\]

由于每个时隙到达服从伯努利分布，空闲期 \(W\) 支持集为 \(\{0,1,2,\ldots\}\)，因此

\[
\Pr\{W=w\}=(1-\lambda)^w\lambda,
\]

\[
\boxed{
\mathbb E[W]=\frac{1}{\lambda}-1.
}
\tag{3}
\]

当缓存非空时，每个时隙以概率 \(q\) 尝试发送，发送成功的条件概率为 \(p\)，所以每个时隙完成一次成功服务的概率为 \(qp\)。因此接入时延 \(D\) 服从几何分布：

\[
\Pr\{D=j\}=(1-qp)^{j-1}qp,\quad j=1,2,\ldots
\]

\[
\boxed{
\mathbb E[D]=\frac{1}{qp}.
}
\tag{4}
\]

## 3. FCFS 下 PAoI 的推导

在 FCFS 中，缓存满时新到分组被丢弃。因此影响 AoI 的分组只能是缓存为空时进入队列的分组。第 \(k\) 个峰值年龄可分解为

\[
\boxed{
A_k^{\rm FCFS}=D_{k-1}+W_k+D_k.
}
\tag{5}
\]

由于 \(\{D_k\}\) 和 \(\{W_k\}\) 独立同分布，由式 (3)、(4) 得到

\[
\begin{aligned}
A^{\rm FCFS}
&=\mathbb E[D_{k-1}]+\mathbb E[W_k]+\mathbb E[D_k]\\
&=2\mathbb E[D]+\mathbb E[W]\\
&=\frac{2}{qp}+\frac{1}{\lambda}-1.
\end{aligned}
\]

所以

\[
\boxed{
A^{\rm FCFS}=\frac{2}{qp}+\frac{1}{\lambda}-1.
}
\tag{6}
\]

由此可见，在给定 \(\lambda\) 时，FCFS 的 PAoI 优化等价于最大化 \(qp\)，即最小化平均接入时延 \(\mathbb E[D]\)。

## 4. LCFS 下 PAoI 的推导

在 LCFS 中，缓存满时新到分组会替换旧分组。因此最终成功发送的 informative packet 不一定是缓存为空后到达的第一个分组，而是成功发送前缓存中的最新分组。此时第 \(k\) 个峰值年龄可写为

\[
\boxed{
A_k^{\rm LCFS}=T_{k-1}+W_k+D_k.
}
\tag{7}
\]

关键是求 \(\mathbb E[T]\)。已知

\[
\Pr\{D=j\}=(1-qp)^{j-1}qp.
\]

若给定 \(D=j\)，服务时间 \(T=i\) 有两种情况。

第一种：\(i=j\)。这说明最终成功的分组就是缓存为空后到达的第一个分组，在之后 \(i-1\) 个时隙没有新分组替换它，因此

\[
\Pr\{T=i\mid D=j\}=(1-\lambda)^{i-1},\quad i=j.
\]

第二种：\(1\le i<j\)。这说明在成功发送前第 \(i\) 个时隙来了一个更新分组，并且之后 \(i-1\) 个时隙没有更新分组到来，因此

\[
\Pr\{T=i\mid D=j\}=\lambda(1-\lambda)^{i-1},\quad 1\le i<j.
\]

综合写为

\[
\boxed{
\Pr\{T=i\mid D=j\}=
\begin{cases}
(1-\lambda)^{i-1}, & i=j,\\
\lambda(1-\lambda)^{i-1}, & 1\le i<j.
\end{cases}
}
\tag{8}
\]

对 \(D\) 求和：

\[
\begin{aligned}
\Pr\{T=i\}
&=\sum_{j=i}^{\infty}\Pr\{T=i\mid D=j\}\Pr\{D=j\}\\
&=\big((1-\lambda)(1-qp)\big)^{i-1}\big(qp+\lambda(1-qp)\big).
\end{aligned}
\]

所以 \(T\) 也是几何型随机变量，其均值为

\[
\boxed{
\mathbb E[T]=\frac{1}{qp+(1-qp)\lambda}.
}
\tag{9}
\]

代入式 (7)：

\[
\begin{aligned}
A^{\rm LCFS}
&=\mathbb E[T]+\mathbb E[W]+\mathbb E[D]\\
&=\frac{1}{qp+(1-qp)\lambda}+\frac{1}{\lambda}-1+\frac{1}{qp}.
\end{aligned}
\]

因此

\[
\boxed{
A^{\rm LCFS}
=\frac{1}{qp}+\frac{1}{qp+(1-qp)\lambda}+\frac{1}{\lambda}-1.
}
\tag{10}
\]

比较式 (6) 和式 (10)，可得

\[
\begin{aligned}
A^{\rm FCFS}-A^{\rm LCFS}
&=\frac{1}{qp}
-\frac{1}{qp+(1-qp)\lambda}\\
&>0.
\end{aligned}
\]

因此在相同 \(q,\lambda,p\) 下，LCFS 的 PAoI 总是小于 FCFS。这是因为 LCFS 会用新分组替换旧分组，成功发送的信息更“新”。

## 5. FCFS 的 PAoI 优化

### 5.1 给定 \(\lambda\) 时只优化 \(q\)

由式 (6) 可知，给定 \(\lambda\) 时，优化问题为

\[
A^{*}_{\rm FCFS|\lambda}
=\min_{0<q\le 1}A^{\rm FCFS}
=\min_{0<q\le 1}\left(\frac{2}{qp}+\frac{1}{\lambda}-1\right).
\]

由于后两项与 \(q\) 无关，所以本质是最小化 \(\mathbb E[D]=1/(qp)\)。

令 \(\hat{\lambda}=n\lambda\)。论文给出的阈值为

\[
\hat{\lambda}_0\approx 0.48.
\]

当 \(\hat{\lambda}>\hat{\lambda}_0\) 时，系统可保持在期望稳态 \(p_L=e^{-1}\)。由固定点方程

\[
p=\exp\left(-\frac{n\lambda q}{\lambda+pq}\right)
\]

令 \(p=e^{-1}\)，则指数项应等于 \(-1\)，于是

\[
\frac{n\lambda q}{\lambda+e^{-1}q}=1.
\]

解得

\[
\boxed{
q^{*}_{\rm FCFS|\lambda}
=\frac{\lambda}{n\lambda-e^{-1}},
\quad \hat{\lambda}>\hat{\lambda}_0.
}
\tag{11}
\]

此时

\[
q^*p=\frac{\lambda e^{-1}}{n\lambda-e^{-1}},
\]

\[
\frac{1}{q^*p}=en-\frac{1}{\lambda}.
\]

代入式 (6) 得

\[
\boxed{
A^{*}_{\rm FCFS|\lambda}
=2en-\frac{1}{\lambda}-1,
\quad \hat{\lambda}>\hat{\lambda}_0.
}
\tag{12}
\]

当 \(\hat{\lambda}\le \hat{\lambda}_0\) 时，若继续增大 \(q\)，系统可能进入双稳态区域并跌落到非期望稳态 \(p_A\)。为了避免该情况，最优 \(q\) 取在边界 \(\lambda=\lambda_1\) 上。利用 Lambert \(W\) 函数的 \(-1\) 分支，可得

\[
\boxed{
q^{*}_{\rm FCFS|\lambda}
=
\frac{4W_{-1}^2\left(-\frac{\sqrt{n\lambda}}{2}\right)}
{n\left[-2W_{-1}\left(-\frac{\sqrt{n\lambda}}{2}\right)-1\right]},
\quad \hat{\lambda}\le \hat{\lambda}_0.
}
\tag{13}
\]

此时 \(p_L^*\) 由固定点方程求得，再代入式 (6)：

\[
\boxed{
A^{*}_{\rm FCFS|\lambda}
=
\frac{n\left[-2W_{-1}\left(-\frac{\sqrt{n\lambda}}{2}\right)-1\right]}
{2W_{-1}^2\left(-\frac{\sqrt{n\lambda}}{2}\right)p_L^*}
+\frac{1}{\lambda}-1.
}
\tag{14}
\]

### 5.2 同时优化 \(q\) 和 \(\lambda\)

若采样率也可调，则问题为

\[
A_{\rm FCFS}^{*}
=\min_{0<q\le 1,\ 0<\lambda\le 1}
\left(\frac{2}{qp}+\frac{1}{\lambda}-1\right).
\]

固定 \(q\) 时，对 \(\lambda\) 求导并结合固定点方程，可得到在期望稳态 \(p_L\) 下的候选最优到达率

\[
\lambda_{p_L}^{*}
=
\frac{
2q\exp\left(-\frac{2}{1+\sqrt{1+\frac{4}{nq}}}\right)
}
{
nq\left(1+\sqrt{1+\frac{4}{nq}}\right)-2
}.
\tag{15}
\]

但是，当 \(q\) 较大时，上式给出的点会落入双稳态区域。为了避免系统跌落到 \(p_A\)，实际最优点落在单稳态和双稳态的边界 \(\lambda=\lambda_1\) 附近。

令

\[
u=nq.
\]

论文将联合最优条件化为关于 \(u\) 的一维方程，数值求解得到

\[
u^*\approx 4.543.
\]

同时对应的聚合到达率为

\[
n\lambda^*\approx 0.4395.
\]

因此 FCFS 联合最优参数为

\[
\boxed{
q_F^*\approx \frac{4.543}{n},
\qquad
\lambda_F^*\approx \frac{0.4395}{n}.
}
\tag{16}
\]

在该点，固定点方程给出

\[
p^*\approx 0.4429,
\]

于是

\[
\frac{2}{q_F^*p^*}\approx 0.994n,
\qquad
\frac{1}{\lambda_F^*}\approx 2.275n.
\]

代回式 (6) 得

\[
\boxed{
A_{\rm FCFS}^{*}\approx 3.27n-1.
}
\tag{17}
\]

这说明 FCFS 下若同时优化 \(q\) 和 \(\lambda\)，最小 PAoI 随网络规模 \(n\) 线性增长。

## 6. LCFS 的 PAoI 优化

### 6.1 给定 \(\lambda\) 时只优化 \(q\)

LCFS 的 PAoI 为式 (10)。式 (10) 中 \(q\) 的影响仍然主要通过接入时延 \(1/(qp)\) 体现；而 \(D\) 的分布与 FCFS/LCFS 服务规则无关。因此，给定 \(\lambda\) 时，LCFS 和 FCFS 的最优接入概率相同，仍为式 (11) 和式 (13)。

当 \(\hat{\lambda}>\hat{\lambda}_0\) 时，取

\[
q^*_{\rm LCFS|\lambda}
=\frac{\lambda}{n\lambda-e^{-1}},
\quad p=e^{-1}.
\]

代入式 (10)，先有

\[
\frac{1}{qp}=en-\frac{1}{\lambda}.
\]

并且

\[
qp+(1-qp)\lambda
=\frac{\lambda^2(n-e^{-1})}{n\lambda-e^{-1}}.
\]

所以

\[
\boxed{
A_{\rm LCFS|\lambda}^{*}
=en+
\frac{n\lambda-e^{-1}}{\lambda^2(n-e^{-1})}
-1,
\quad \hat{\lambda}>\hat{\lambda}_0.
}
\tag{18}
\]

当 \(\hat{\lambda}\le\hat{\lambda}_0\) 时，令

\[
\alpha=
\frac{
n\left[-2W_{-1}\left(-\frac{\sqrt{n\lambda}}{2}\right)-1\right]
}
{
4W_{-1}^2\left(-\frac{\sqrt{n\lambda}}{2}\right)p_L^*
}.
\]

此时 \(\alpha=1/(q^*p_L^*)\)，所以

\[
\boxed{
A_{\rm LCFS|\lambda}^{*}
=
\frac{\alpha}{1+\lambda(\alpha-1)}
\alpha+\frac{1}{\lambda}-1.
}
\tag{19}
\]

### 6.2 同时优化 \(q\) 和 \(\lambda\)

对 LCFS 来说，较大的 \(\lambda\) 会更频繁地用新分组替换旧分组，使最终成功发送的分组更新鲜。因此 LCFS 与 FCFS 的联合优化结果差别很大。

在期望稳态 \(p_L=e^{-1}\) 下，最优接入概率满足

\[
q=\frac{\lambda}{n\lambda-e^{-1}}.
\]

将该式代入 LCFS 的 PAoI，并对 \(\lambda\) 求导，论文得到

\[
\frac{\partial A^{\rm LCFS}}{\partial \lambda}
=
\frac{g(\lambda)}
{\left((nq\lambda+(1-nq)\lambda^2)(n\lambda-e^{-1})\right)^2},
\tag{20}
\]

其中

\[
g(\lambda)
=n(e^{-1}-n)\lambda^2
+2e^{-1}(n-e^{-1})\lambda.
\]

令 \(g(\lambda)=0\)，得到两个根

\[
\lambda_a=0,
\qquad
\lambda_b=\frac{2e^{-1}}{n}.
\]

另一方面，由 \(q\in(0,1]\) 可知

\[
\lambda\ge \frac{e^{-1}}{n-1}.
\]

讨论单调性可知，候选最优点为

\[
\lambda=\frac{e^{-1}}{n-1}
\quad\text{或}\quad
\lambda=1.
\]

当 \(\lambda=e^{-1}/(n-1)\) 时有 \(q=1\)，但此时系统容易落入双稳态区域，不能保证工作在期望稳态 \(p_L\)。因此可行且稳定的最优选择为

\[
\boxed{
\lambda_L^*=1.
}
\]

代入

\[
q=\frac{\lambda}{n\lambda-e^{-1}}
\]

得到

\[
\boxed{
q_L^*=\frac{1}{n-e^{-1}},
\qquad
\lambda_L^*=1.
}
\tag{21}
\]

再由 \(p=e^{-1}\) 得

\[
\frac{1}{q_L^*p}=en-1.
\]

根据式 (10)，当 \(\lambda=1\) 时

\[
\frac{1}{qp+(1-qp)\lambda}=1,
\qquad
\frac{1}{\lambda}-1=0.
\]

因此严格由式 (10) 代回得到

\[
A_{\rm LCFS}^{*}=en.
\]

论文定理 4 将该结果写为

\[
\boxed{
A_{\rm LCFS}^{*}=en+1.
}
\tag{22}
\]

二者只差一个离散时隙常数，不影响大规模网络下的渐近比较。手写周报时若要完全贴合论文定理，可写式 (22)；若从式 (10) 自洽推导，则写 \(en\) 并注明差一个时隙计数常数。

## 7. FCFS 与 LCFS 的最优 PAoI 比较

联合优化下，

\[
A_{\rm FCFS}^{*}\approx 3.27n-1,
\]

\[
A_{\rm LCFS}^{*}\approx en \quad \text{或按论文定理写为 } en+1.
\]

当 \(n\to\infty\) 时，常数项可以忽略，于是

\[
\begin{aligned}
\lim_{n\to\infty}
\frac{A_{\rm FCFS}^{*}-A_{\rm LCFS}^{*}}
{A_{\rm FCFS}^{*}}
&=
\frac{3.27-e}{3.27}\\
&\approx 0.1687.
\end{aligned}
\]

因此

\[
\boxed{
\text{大规模接入场景下，LCFS 相比 FCFS 可降低约 }16.8\%\text{ 的最小 PAoI。}
}
\tag{23}
\]

但 LCFS 获得该年龄增益的代价是

\[
\lambda_L^*=1,
\]

即每个节点每个时隙都要采样一次；而 FCFS 的最优采样率为

\[
\lambda_F^*\approx \frac{0.4395}{n}\ll 1.
\]

所以 LCFS 虽然信息更新鲜，但采样能耗明显更高。

## 8. 年龄-能耗权衡推导

定义能效为成功传输的信息比特数与总能耗之比：

\[
\eta
=
\lim_{z\to\infty}
\frac{zk_b}
{\sum_{k=1}^{z}\bar E\,Y_k},
\tag{24}
\]

其中 \(k_b\) 是每个分组携带的信息比特数，\(\bar E\) 是单个节点每个时隙平均能耗，\(Y_k=W_k+D_k\) 是相邻两次成功更新之间的间隔。

由前面结果：

\[
\boxed{
\mathbb E[Y]
=\mathbb E[W]+\mathbb E[D]
=\frac{1}{\lambda}-1+\frac{1}{qp}.
}
\tag{25}
\]

单节点每个时隙的平均能耗由三部分组成：

\[
E_S:\ \text{采样能耗；}
\]

\[
E_T:\ \text{发送能耗；}
\]

\[
E_B:\ \text{静默基线能耗。}
\]

若有效采样率为 \(\lambda_e\)，负载概率为 \(\rho\)，则

\[
\boxed{
\bar E=\lambda_eE_S+\rho qE_T+(1-\rho q)E_B.
}
\tag{26}
\]

在联合 PAoI 最优点，FCFS 中

\[
q_F^*\approx \frac{4.543}{n},
\qquad
\lambda_F^*\approx \frac{0.4395}{n},
\qquad
p^*\approx 0.4429.
\]

于是

\[
\rho_F=\frac{\lambda_F^*}{\lambda_F^*+p^*q_F^*}
\approx 0.1793,
\]

\[
\rho_Fq_F^*
\approx \frac{0.8146}{n}.
\]

FCFS 中缓存满时新采样没有意义，为节能可只在缓存为空时采样，所以

\[
\lambda_{e,F}=(1-\rho_F)\lambda_F^*
\approx \frac{0.3607}{n}.
\]

因此

\[
\boxed{
\bar E_{\rm FCFS}
=
\frac{0.3607}{n}E_S
+\frac{0.8146}{n}E_T
+\left(1-\frac{4.543}{n}\right)E_B.
}
\tag{27}
\]

LCFS 联合最优点满足

\[
\lambda_L^*=1,
\qquad
q_L^*=\frac{1}{n-e^{-1}}\approx \frac{1}{n},
\qquad
\rho_L\approx 1.
\]

LCFS 为保持最新信息，每个时隙都采样，因此

\[
\lambda_{e,L}=1.
\]

所以

\[
\boxed{
\bar E_{\rm LCFS}
=
E_S+\frac{1}{n}E_T+\left(1-\frac{1}{n}\right)E_B.
}
\tag{28}
\]

由式 (25)，在 FCFS 联合最优点

\[
\mathbb E[Y_F]\approx 2.772n-1.
\]

在 LCFS 联合最优点

\[
\mathbb E[Y_L]\approx 2.718n.
\]

因此能效可写为

\[
\boxed{
\eta_{\rm FCFS}
=
\frac{k_b}
{
\left(
\frac{0.3607}{n}E_S
+\frac{0.8146}{n}E_T
+\left(1-\frac{4.543}{n}\right)E_B
\right)(2.772n-1)
}.
}
\tag{29}
\]

\[
\boxed{
\eta_{\rm LCFS}
=
\frac{k_b}
{
\left(
E_S+\frac{1}{n}E_T+\left(1-\frac{1}{n}\right)E_B
\right)2.718n
}.
}
\tag{30}
\]

由式 (27)、(28) 可见，当 \(n\) 很大时

\[
\bar E_{\rm LCFS}-\bar E_{\rm FCFS}\to E_S.
\]

这说明大规模网络中，LCFS 的额外能耗主要来自每个时隙都要采样。结论是：

\[
\boxed{
\text{LCFS 用更高采样能耗换取更低 PAoI，FCFS 的能效通常更高。}
}
\]

## 9. 最终复现结论

本文的核心推导可以概括为：

1. 通过 HoL 分组固定点方程

\[
p=\exp\left(-\frac{n\lambda q}{\lambda+pq}\right)
\]

刻画 Slotted Aloha 的成功概率和双稳态特性。

2. FCFS 下

\[
A^{\rm FCFS}=\frac{2}{qp}+\frac{1}{\lambda}-1.
\]

3. LCFS 下

\[
A^{\rm LCFS}
=\frac{1}{qp}
+\frac{1}{qp+(1-qp)\lambda}
+\frac{1}{\lambda}-1.
\]

4. 给定 \(\lambda\) 时，两种服务规则的最优 \(q\) 相同，因为二者都需要最小化接入时延 \(1/(qp)\)。

5. 联合优化时：

\[
q_F^*\approx \frac{4.543}{n},
\quad
\lambda_F^*\approx \frac{0.4395}{n},
\quad
A_F^*\approx 3.27n-1.
\]

\[
q_L^*=\frac{1}{n-e^{-1}},
\quad
\lambda_L^*=1,
\quad
A_L^*\approx en.
\]

6. 大规模网络中 LCFS 的最小 PAoI 约比 FCFS 低

\[
16.8\%.
\]

7. 但 LCFS 要求 \(\lambda_L^*=1\)，即每个节点每个时隙都采样，导致能耗显著增加；FCFS 的最优采样率随 \(1/n\) 下降，因此能效更高。这体现了服务规则选择中的年龄-能耗权衡。
