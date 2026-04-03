下面这版我按你现在的进度来定：**你已学完 Lecture 3**，所以最合理的目标不是“继续往后听”，而是先把 **L1–L3 打牢到可证明、可建模、可写 CVXPY**，然后再进入问题标准型、对偶和算法。EE364A 官方定位就是：识别并求解应用中的凸优化问题，内容覆盖凸集、凸函数、凸问题、凸分析基础、LP/QP/SDP、最优性条件、对偶理论、内点法，以及在机器学习、统计、控制、金融等领域的应用；课程要求较强线代基础，并明确使用 **Python + CVXPY**。([EE364a](https://ee364a.stanford.edu/))

你上传的全套课件我会作为我们后续答疑的主参考：[bv_cvxslides.pdf](sandbox:/mnt/data/bv_cvxslides.pdf)。

## 一、已学内容巩固与掌握度考察

### 1）Lecture 1–3 核心框架

**Lecture 1：Introduction / Convex optimization**
你必须真正吃透三件事：
第一，标准优化问题长什么样：目标、显式约束、变量、可行点、最优值。
第二，什么叫凸优化：**目标和不等式约束凸，等式约束仿射**。
第三，为什么这类问题重要：不是“线性才容易”，而是“**凸才容易**”；课程也强调可用 CVXPY 这种 DSL 快速建模和求解。这个层面不是公式课，而是“建模观”入门。([EE364a](https://ee364a.stanford.edu/))

**Lecture 2：Convex sets**
核心对象是：affine set、convex set、convex hull、convex cone、hyperplane / halfspace、球与椭球、norm ball / norm cone、polyhedron、PSD cone。然后是两大方法：
一是“标准凸集 + 保凸操作”来判集合凸性；
二是 generalized inequalities、分离超平面、支撑超平面。
这一讲最重要的不是背定义，而是能把图像和代数式一一对应起来。

**Lecture 3：Convex functions**
核心链条是：
定义 → 沿直线限制 → 一阶条件 → 二阶条件/Hessian → epigraph/sublevel → Jensen → 保凸运算 → constructive convex analysis / DCP。
这讲结束后，你应该已经能判断常见函数的凸性，并理解“不是所有凸函数都适合直接写成 DCP 表达式”。

### 2）L1–L3 你必须熟练掌握的考点

下面这些，我建议你以“**看到就能口头解释 + 手写证明骨架**”为标准：

1. 凸优化问题的定义，以及为什么 equality constraint 必须是 affine。
2. affine / convex / cone / convex cone 的区别与联系。
3. hyperplane、halfspace、polyhedron、ellipsoid、PSD cone 的几何含义。
4. convex function、strictly convex、concave、epigraph、sublevel set。
5. 限制到任意直线判凸的思想。
6. 一阶判凸：
   [
   f(y)\ge f(x)+\nabla f(x)^T(y-x)
   ]
7. 二阶判凸：
   [
   \nabla^2 f(x)\succeq 0
   ]
8. Jensen 不等式的直观意义：**波动会抬高凸函数的平均值**。
9. 保凸操作：非负加权和、仿射复合、pointwise max/supremum、部分最小化、perspective。
10. DCP 是**充分条件**不是必要条件。

### 3）按 EE364A 风格给你的掌握度检查题

先不给答案，你做完我可以逐题批改。

**概念解释题**

1. 解释 affine set 和 convex set 的区别，并各举一个“是仿射但不是线性子空间”的例子。
2. 为什么 halfspace 是凸的，但一般不是 affine 的？
3. 解释 epigraph 为什么能刻画函数凸性。
4. 为什么 (S_+^n) 是 convex cone，但通常不是 polyhedron？
5. 解释 Jensen 不等式，并给出“概率/波动”直观解释。
6. 为什么 DCP 只能保证“可验证的凸”，却不能覆盖全部凸函数？

**基础推导题**

1. 证明任意多个凸集的交仍是凸集。
2. 证明 (f(Ax+b)) 在 (f) 凸时仍凸。
3. 推导二次函数
   [
   f(x)=\frac12 x^TPx+q^Tx+r
   ]
   的梯度和 Hessian，并说明何时凸。
4. 证明 (|Ax-b|_2^2) 是凸函数。
5. 证明 sublevel set of convex function 是 convex。
6. 证明
   [
   \max_i(a_i^Tx+b_i)
   ]
   是凸函数。

**简单判断题**
判断下列函数/集合是否凸，并说明你用的工具：

1. (f(x)=\log\sum_i e^{x_i})
2. (f(x,y)=xy)
3. (f(x)=|Ax+b|_\infty)
4. (C={x\mid x^TAx\le 1})（分别讨论 (A\succeq 0)、(A) 不定）
5. (f(x)=\sqrt{1+x^2})
6. (f(x,y)=\dfrac{(x-y)^2}{1-\max(x,y)}), (x<1,y<1)

------

## 二、指定 GitHub 项目解析

这个仓库本质上是一个 **CVX101 / Boyd 凸优化课程的 Python + CVXPY 作业实现仓库**。README 明确写了它是 “Convex Optimization HW with python and cvxpy”，目录有 `handout/`、`hws/`、`slides/`，而且 README 把内容按 HW3、HW4、HW5、HW6、HW7、HW9、HW10 列了出来，分别覆盖凸优化问题、对偶、拟合、统计估计、几何问题、无约束最小化、等式约束最小化等主题。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

它和 EE364A 的关系是：**不是官方作业仓库**，但它的主题编排和 EE364A 主线高度一致，很适合作为你的“课程平行代码实战本”。尤其适合你这种已经在看 Stanford slides、希望同步写 CVXPY 的自学方式。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

### 运行所需环境

能明确确认的最低配置是：

- **语言**：Python
- **建模库**：CVXPY
- **交互形式**：仓库语言几乎全是 **Jupyter Notebook**
- **建议环境**：Anaconda 或 venv + JupyterLab/Notebook
- **课程官方支持栈**：Stanford EE364A 明确只支持 **Python 和 CVXPY**，不支持 Convex.jl、CVX、CVXR。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

我没有在仓库根目录看到 `requirements.txt`、`environment.yml` 或 `setup.py`，所以它**没有把版本锁死**。实操上你至少应先装好：`python`、`jupyter`、`cvxpy`；其余如 `numpy/matplotlib` 往往也会用到，但 README 没有明确钉版本，我不建议你盲目照搬旧环境。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

------

## 三、分阶段学习路线 + 代码实战时间规划

### 1）Lecture 3 之后的主线

按 EE364A 官方课程主线，你接下来会进入：**Convex optimization problems → Duality → Approximation/fitting → Statistical estimation → Geometric problems → Unconstrained minimization → Equality constrained minimization → Interior-point methods**。官方课程描述也把标准凸问题、对偶理论、最优性条件、内点法列为核心内容。([EE364a](https://ee364a.stanford.edu/))

### 2）最适合你的节奏

我建议按 **8 周自学节奏** 走，每周“2 次理论 + 1 次代码 + 1 次复盘”。

**第 1 周：Lecture 4 — Convex optimization problems**
重点：标准型、可行/最优/局部最优、LP/QP/QCQP/SOCP/SDP/GP、problem transformations、DCP。
实战：仓库 HW3。先做 “Hello World in CVX/CVXPY”，再做 Boolean LP heuristic、Portfolio optimization。
目标：会把数学问题翻译成标准凸形式。([Stanford University](https://web.stanford.edu/class/ee364a/lectures/problems.pdf))

**第 2 周：Lecture 5 — Duality**
重点：Lagrangian、dual function、weak/strong duality、Slater、KKT 直觉。
实战：仓库 HW4（扰动分析、simple example、option price bounds）。
目标：会从 primal 写出 dual，并能解释 dual variable 的物理/统计意义。([EE364a](https://ee364a.stanford.edu/))

**第 3 周：Lecture 6 — Approximation and fitting**
重点：拟合类目标、minimax、鲁棒拟合、范数误差。
实战：仓库 HW5（censored data fitting、minimax rational fit）。
目标：把“拟合问题”一眼看成 convex modeling 问题。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

**第 4 周：Lecture 7 — Statistical estimation**
重点：MLE 的凸形式、概率约束、风险和估计。
实战：仓库 HW6（单调非负信号的最大似然、worst-case probability of loss）。
目标：把统计估计和负对数似然、约束、风险联系起来。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

**第 5 周：Lecture 8 — Geometric problems**
重点：分类、度量学习、最大体积、几何解释。
实战：仓库 HW7（3-way classification、sphere fitting、pseudo-metric learning、maximum volume rectangle）。
目标：体会“几何问题 = 凸问题”的建模味道。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

**第 6 周：Lecture 9 — Unconstrained minimization**
重点：gradient method、Newton method、收敛、步长、数值实现。
实战：仓库 HW9 里先做 Q1，再挑 1–2 个应用题。
目标：不只会调用 solver，也会理解一阶/二阶方法。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

**第 7 周：Lecture 10 — Equality constrained minimization**
重点：KKT matrix、消元、等式约束 Newton。
实战：仓库 HW10 的 team ability MLE、allocation/interdiction。
目标：会写带等式约束的最优性条件，并能解释 KKT 系统。([GitHub](https://github.com/PKUFlyingPig/Standford_CVX101))

**第 8 周：Lecture 11 + 总复盘**
重点：barrier、central path、barrier method、primal-dual interior-point。
实战：自己用 CVXPY 复现一个 LP/QP/SOCP，并写一份“从建模到求解到解释”的小报告。
目标：建立全课程闭环。

------

## 四、EE364A 专属高效学习方法

1. **每一讲只抓三件事**：定义、判定工具、典型模型。
   EE364A 的抽象感，主要来自你一上来就想“全懂”。正确方式是每讲固定问：
   “对象是什么？”“怎么判？”“它最后落到什么问题模型？”
2. **每学一个定理，必须配一个正例和一个反例**。
   比如 separately convex 但 not jointly convex 的 (xy)；凸函数但 CVXPY 不一定识别的 (\sqrt{1+x^2}) 写法。课件专门强调 DCP 只是 sufficient，不是 necessary。
3. **判凸时优先用结构，不优先硬算 Hessian。**
   课件明确给了三类方法，但真正常用的是：
   “已知原子函数 + 保凸操作 + DCP 规则”。
   Hessian 更像简单函数的检查器，不是日常主工具。
4. **代码顺序必须固定：数学式 → 曲率分析 → DCP 写法 → 求解 → 验证。**
   不要一上来就 `prob.solve()`。先问：
   目标是 convex 吗？约束是 DCP 吗？有没有更规范的原子函数写法？
5. **错题复盘要写成“误判类型”而不是只记答案。**
   你可以把错误分成四类：
   “定义混淆”“联合/分别凸混淆”“Hessian/PSD 混淆”“DCP 写法错误”。
   这样复盘才会让后面越来越快。
6. **AI 学生最该注意的点**
   你未来最常用到的不是 barrier 法推导细节，而是：

- 会识别 convex subproblem
- 会写 regularized estimation
- 会理解 dual / KKT / support hyperplane
- 会把统计、几何、学习问题改写成 CVXPY 能解的形式
  这比“死抠算法史”更值。EE364A 官方目标本身也强调：识别问题、掌握有计算价值的理论、并能在研究和应用中用起来。([EE364a](https://ee364a.stanford.edu/))

------

## 五、学完 EE364A 后应具备的核心能力

**理论能力**
你应能独立证明常见集合/函数的凸性，熟练使用一阶/二阶条件、epigraph、Jensen、KKT、Slater、weak/strong duality；并能解释为什么凸问题“局部最优就是全局最优”。([EE364a](https://ee364a.stanford.edu/))

**建模能力**
你应能把实际问题稳定改写成 LP、QP、SOCP、SDP、GP 或标准凸形式，并知道什么时候该用 epigraph、slack、change of variables、partial minimization、perspective。([Stanford University](https://web.stanford.edu/class/ee364a/lectures/problems.pdf))

**编程求解能力**
你应能用 CVXPY 写出规范 DCP 模型，调用求解器、检查约束残差和最优值、解释 dual value，并辨别“数学上凸”与“语法上 DCP 可验证”之间的差别。([EE364a](https://ee364a.stanford.edu/))

------

## 六、自我能力检测方案

给你一套可直接执行的自测法。

**A. 理论测试（90 分钟）**
闭卷做 12 题：
4 题概念解释，4 题判凸/判集合凸，2 题 KKT/duality，2 题建模改写。
标准：80% 以上且没有“定义级混淆”。

**B. 建模测试（每题 30–45 分钟）**
自己把下面三题写成标准凸问题：

1. 带 (L_1) 正则的回归
2. 最坏情形鲁棒线性约束
3. 近似最优参数区域的椭球近似
   标准：你能说清变量、目标、约束、曲率来源。

**C. 编程测试（3 个 notebook）**

1. 非负最小二乘
2. 稀疏回归或 piecewise-linear minimization
3. 一个 duality/KKT 验证小实验
   标准：代码可运行、模型是 DCP、结果有解释，不只贴数值。

**D. 真掌握的标志**
不是“会做作业”，而是你看到新问题时能自然问出：
“变量是什么？”
“目标/约束谁是 convex？”
“能不能写成标准型？”
“CVXPY 该怎么表达？”

------

## 七、凸优化能力的实际应用价值

**机器学习 / AI**
最直接的落点是 least squares、ridge/Lasso、logistic regression 的凸版本、最大似然估计、稀疏建模、核方法、度量学习、鲁棒学习，以及大量非凸问题中的 convex surrogate 或 convex subproblem。官方课程也明确把 statistics and machine learning 列为核心应用方向。([EE364a](https://ee364a.stanford.edu/))

**深度学习**
深度网络训练整体非凸，但你会反复遇到凸工具：正则化、投影、凸上界、近端子问题、对偶松弛、鲁棒训练中的局部凸子问题。真正强的不是“把一切都当凸问题”，而是知道**哪里能凸化、哪里不能**。

**量化金融 / 控制 / 运筹 / 视觉 / 科研**
组合优化的松弛、风险—收益权衡、鲁棒控制、资源分配、分类与几何拟合、约束估计、实验设计、论文中的上界与可解替代模型，都大量依赖凸优化。课程官方也把 finance、control、signal processing、circuit design 等列为主要应用场景。([EE364a](https://ee364a.stanford.edu/))

**升学 / 科研 / 就业**
这门课最大的价值不是“多会一个求解器”，而是你会形成一种非常稀缺的能力：
**把模糊问题变成严格、可证、可算的模型。**
这对读研、做科研、算法岗、量化岗、控制/机器人、ML 系统岗都很有含金量。

------

如果你愿意，我下一步就按这个计划继续，先给你做一份 **EE364A Lecture 1–3 专属测验卷**，然后再开始 **Lecture 4 学习清单 + CVXPY 实战模板**。