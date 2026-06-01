# COMPSCI 713 7-Day Bilingual Exam Sprint Guide

面向对象：中英文学习的中国留学生  
目标：短期内最大化考试分数，优先覆盖 test/final 高频短答题  
使用材料：当前目录 lecture PDFs + `Test_2024` + `Test_2024/MidTest`

---

## Chapter 1. 使用指南 / How To Use This Guide

这份手册不是普通笔记，而是冲刺型答题手册。你的目标不是“看懂所有 PDF”，而是在 7 天内把最常考的问题变成可以稳定写出来的英文答案。

### 1.1 核心原则

1. 先题后课件  
   先看历年题在问什么，再回 lecture 找概念。COMPSCI 713 的题多为 short-answer，得分点通常是：定义、机制、优点、例子、对比。

2. 中文理解，英文输出  
   中文用于理解概念，考试必须练英文表达。每个主题至少背 1 个 30 秒答案和 1 个 2 分钟答案。

3. 主动回忆优先  
   不要反复阅读。每学完一节，合上资料，用英文写出关键词：definition, mechanism, advantage, example。

4. 间隔复习  
   新内容当天学，第二天复，第四天复，第七天考前复。忘记是正常现象，复习必须安排在快忘的时候。

5. 质量大于长度  
   Test instructions 明确强调 concise and clear, plain English。短答题不需要长篇，关键是命中 marking points。

### 1.2 每天固定流程

每天建议 3 小时。如果只有 2 小时，保留主动回忆和刷题，减少阅读。

| 时间 | 任务 | 做法 |
|---|---|---|
| 30 min | 速读输入 | 只读本手册对应章节，不翻完整 PDF |
| 45 min | 主动回忆 | 看中文提示，写英文关键词 |
| 60 min | 题型输出 | 做 test/final 对应题，限时写答案 |
| 30 min | 错题修正 | 用红笔补 marking point，不重抄全文 |
| 15 min | 睡前复述 | 口头解释 3 个概念，中文转英文 |

### 1.3 7 天路线

| Day | 重点 | 输出目标 |
|---|---|---|
| Day 1 | Symbolic Logic, FOL, LNN | 会做 implication / truth table / LNN bounds |
| Day 2 | KG, TransE, KR, CART | 会写 TransE 和 greedy CART |
| Day 3 | Fuzzy Logic, Naive Bayes, Decision Forest | 会区分 vagueness vs uncertainty，树 vs 森林 |
| Day 4 | Search, RL, DQN, MCTS | 会写 BFS/UCS, UCB1, DQN 两个网络 |
| Day 5 | GA, NEAT, Robotics | 会设计 fitness function，解释 NEAT 应用 |
| Day 6 | SSL, Continual Learning, LLM route | 会写 8-10 分长答模板 |
| Day 7 | 全真模拟 + 错题回炉 | 完成 mixed mock，背最后模板 |

### 1.4 英文短答万能结构

多数题可以用这个结构：

```text
Definition: X means ...
Mechanism: It works by ...
Why useful: This is useful because ...
Example: For example, ...
Limitation / trade-off: However, ...
```

如果题目是“compare / contrast”，用：

```text
In A, ...
In B, ...
The key difference is ...
This matters because ...
```

如果题目是“application”，用：

```text
For this application, the state/input would include ...
The action/output would be ...
The objective/fitness/reward would measure ...
The method helps because ...
```

### 1.5 考前 2 小时策略

1. 不再读完整 lecture。
2. 背 Chapter 10 的 final templates。
3. 每个高频主题写 3 个关键词。
4. 重做错题，不看答案先写。
5. 最后 20 分钟只看公式和易错点。

---

## Chapter 2. Exam Map / 高频考点地图

### 2.1 A 级必背

这些主题已经在 sample/actual/final 中反复出现，必须会写英文答案。

| Topic | 常见问法 | 必背得分点 |
|---|---|---|
| Propositional logic | Given not outcome, deduce input | implication, modus tollens, De Morgan |
| FOL | Translate or reason with forall / exists | instantiate rule, contrapositive reasoning |
| LNN | Bounds / soft logic / safety | lower-upper bounds, threshold, uncertainty |
| TransE / KG embeddings | How embeddings help KG completion | entity vector, relation vector, h + r approx t |
| CART | Why greedy | local best split, impurity reduction, no look-ahead |
| Fuzzy logic | Rule with vague terms | membership in [0,1], AND as min/product |
| Random forest | Bagging / feature bagging | random subset, decorrelation, ensemble strength |
| DQN | Two networks and bootstrapping | online network, target network, TD target |
| SSL | Pretext vs downstream | representation learning, downstream is true evaluation |
| Continual learning | Replay and catastrophic forgetting | old samples/pseudo-samples, stability-plasticity |

### 2.2 B 级高概率

| Topic | 常见问法 | 重点 |
|---|---|---|
| BFS vs UCS | Different edge costs | BFS level-order, UCS least path cost |
| MCTS / UCB1 | Explain formula terms | exploitation, exploration, C parameter |
| GA / robot controller | Fitness function design | target speed/direction/height, stability |
| NEAT | Evolve robot/ANN controller | topology + weights, mutation, fitness |
| Decision tree vs forest | When tree preferable | interpretability, low resources, small data |
| Naive Bayes | Why naive | conditional independence, feature likelihoods |
| LLM technical route | Build domain LLM platform | data, preprocessing, fine-tuning, tools, evaluation |

### 2.3 C 级了解

GraphCast / AlphaGo / robots may appear as application questions. Do not memorize every technical detail. Memorize reusable explanation patterns: input/state, model/action, objective, why useful.

---

## Chapter 3. Symbolic Logic and First-Order Logic

Sources: `W2L1_SymbolicLogic_v2.pdf`, `W2L2_LogicNeuralNetworks_v3.pdf`, 2025/2026 mid-test.

### 3.1 中文理解

命题逻辑处理完整陈述，例如 P: door open。每个命题只有 true/false。最常考的是 implication：

```text
P -> Q
```

它只有在 P true 且 Q false 时为 false。考试最容易扣分的是把 `P -> Q` 错当成 `Q -> P`。看到结果 Q 成立，不能反推出 P 成立。

如果给出：

```text
(P or Q) -> R
not R
```

可以用 modus tollens：

```text
not R => not (P or Q) => not P and not Q
```

如果给出：

```text
(I and F) -> E
not E
```

则：

```text
not E => not (I and F) => not I or not F
```

注意：AND 和 OR 反过来时，De Morgan 结果不同。

FOL 加入变量和量词。`forall x` 表示所有个体，`exists x` 表示至少一个。常见推理：

```text
forall x (Cheat(x) -> Disqualified(x))
not Disqualified(Alice)
therefore not Cheat(Alice)
```

### 3.2 English Exam Wording

**Propositional logic answer template**

```text
Given the rule (P or Q) -> R and the observation not R, we can apply modus tollens.
Therefore, not (P or Q) must hold. By De Morgan's law, this is equivalent to not P and not Q.
So the door was not open and the motion sensor was not triggered.
```

**FOL answer template**

```text
From the universal rule forall x (Cheat(x) -> Disqualified(x)), instantiate x as Alice:
Cheat(Alice) -> Disqualified(Alice).
Given not Disqualified(Alice), apply modus tollens.
Therefore, Alice did not cheat.
```

**Translate "Not all birds can fly"**

```text
not forall x Fly(x)
```

Equivalent:

```text
exists x not Fly(x)
```

### 3.3 高频题型

1. Rule: `(A and B) -> C`, observed `not C`. What follows?  
   Answer: `not (A and B)`, so `not A or not B`.

2. Rule: `(A or B) -> C`, observed `not C`. What follows?  
   Answer: `not (A or B)`, so `not A and not B`.

3. Rule: `forall x (A(x) -> B(x))`, observed `not B(a)`. What follows?  
   Answer: `not A(a)`.

### 3.4 易错点

| Wrong | Correct |
|---|---|
| Seeing Q and concluding P from P -> Q | This is affirming the consequent; invalid |
| `not (A and B) = not A and not B` | Correct is `not A or not B` |
| `not (A or B) = not A or not B` | Correct is `not A and not B` |
| `not forall x P(x)` means none | It means at least one not P |

### 3.5 Active Recall

Q: When is `P -> Q` false?  
A: Only when P is true and Q is false.

Q: What is modus tollens?  
A: From `P -> Q` and `not Q`, infer `not P`.

Q: What is the difference between `not forall` and `forall not`?  
A: `not forall x P(x)` means at least one counterexample; `forall x not P(x)` means all fail.

---

## Chapter 4. LNN, Fuzzy Logic, Vagueness and Uncertainty

Sources: `W2L2_LogicNeuralNetworks_v3.pdf`, `W5L1_Soft_Computing-1.pdf`, 2025/2026 tests.

### 4.1 Logic Neural Networks

中文理解：LNN 把逻辑规则和神经网络结合。传统 Boolean logic 只有 0/1，而 LNN 可以处理连续 truth values 或 lower/upper bounds。这样既能表达逻辑结构，也能学习和处理不确定性。

Example:

```text
HeatingOn <- Cold AND AtHome
Cold = 0.9
AtHome = 0.4
```

如果 AND 用 product，则 output 约为 0.36。如果 threshold 是 0.7，通常不会 activate heating。

### 4.2 LNN Bounds Template

```text
Using bounds allows the system to represent uncertainty explicitly instead of committing to a single probability.
In safety-critical applications, this supports conservative decision-making. For example, if the lower bound is not high enough, the system can avoid making an overconfident action.
Bounds are also useful when inputs are noisy or incomplete, because uncertainty can be propagated through the logical rules.
```

For OR rule:

```text
L(A or B) = max(LA, LB)
U(A or B) = max(UA, UB)
```

For AND in fuzzy/LNN-style explanation, common simple forms:

```text
min(A, B)
product A * B
```

Use the form given by the question. If not specified, explain qualitatively.

### 4.3 Fuzzy Logic

中文理解：Fuzzy logic 处理“模糊边界”的概念，例如 tall, high risk, almost excellent。它不是概率，而是 membership degree。

Key sentence:

```text
Fuzzy logic asks "to what degree?", while probability asks "how likely?"
```

Example:

```text
mu_Tall(183 cm) = 0.6
```

This means 183 cm belongs to the fuzzy set Tall with degree 0.6. It does not mean there is a 60% probability that the person is tall.

### 4.4 Traditional Logic vs Fuzzy Logic Template

```text
In traditional logic, STRONG and HEAVY are crisp Boolean conditions. Each is either true or false. The rule fires only if both are true.

In fuzzy logic, STRONG and HEAVY have degrees of membership in [0,1]. The AND operator can be implemented as min(mu_strong, mu_heavy) or as a product. The result is a graded suitability score rather than a binary decision.
```

### 4.5 Vagueness vs Uncertainty

| Case | Type | Why |
|---|---|---|
| "high risk patient" | Vagueness | blurry boundary, degree concept |
| "alarm went off; was there burglary?" | Uncertainty | unknown actual state |
| "74 is almost excellent" | Vagueness | graded linguistic category |
| spam filter from incomplete evidence | Uncertainty | inferring unknown class from evidence |

Exam wording:

```text
This is vagueness because the concept has blurry boundaries and is a matter of degree.
```

```text
This is uncertainty because the real state of the world is unknown and must be inferred from incomplete evidence.
```

---

## Chapter 5. Knowledge Representation, KG and TransE

Sources: `W3L1_KG-2.pdf`, `W3L2_KG_for_AI-2.pdf`, 2025/2026 tests.

### 5.1 Knowledge Representation

中文理解：KR 是 AI 中存储、检索、推理知识的方法。它把 raw data 变成结构化知识，让系统可以 inference。

Five useful requirements:

| Requirement | 中文 | Example |
|---|---|---|
| Expressiveness | 表达复杂知识 | traffic rules, road conditions |
| Computational efficiency | 快速处理 | fraud detection |
| Scalability | 可扩展 | Google Knowledge Graph |
| Interpretability | 可解释 | medical diagnosis |
| Modifiability | 可更新 | chatbot updates |

### 5.2 Structured vs Unstructured Knowledge

```text
Structured knowledge is organized in a predefined format, such as tables, ontologies, or knowledge graphs.
Unstructured knowledge is free-form, such as text, images, videos, or PDFs.
```

### 5.3 Knowledge Graph Embeddings

中文理解：KG embedding 把实体和关系映射成向量，这样模型可以用数值方法做 link prediction / relation prediction。

Exam answer:

```text
Entity and relation embeddings represent symbolic entities and relations as dense vectors in a continuous space. They allow the model to capture semantic patterns numerically and support knowledge graph completion.
For example, in link prediction, given (Einstein, bornIn, ?), the model can use embeddings to predict a likely missing tail entity.
```

### 5.4 TransE

Core idea:

```text
h + r approx t
```

Scoring:

```text
f(h, r, t) = ||h + r - t|| using L1 or L2 distance
```

Exam template:

```text
TransE is a translation-based embedding model. It represents entities and relations as vectors in the same space. For a valid triple (h, r, t), the relation vector r should translate the head entity h close to the tail entity t, so h + r is approximately t.
Its scoring function measures the distance ||h + r - t||. A smaller score means the triple is more likely to be true.
```

### 5.5 Active Recall

Q: What is KG completion?  
A: Predicting missing entities or relations in a knowledge graph.

Q: What are common KG inference tasks?  
A: Link prediction `(h, r, ?)` or `(?, r, t)`, and relation prediction `(h, ?, t)`.

Q: In TransE, what does a small score mean?  
A: The triple is more plausible.

---

## Chapter 6. Decision Trees, Forests, CART and Naive Bayes

Sources: `W4L2_Decision_tree_and_ensemble.pdf`, `W5L1_Soft_Computing-1.pdf`, 2024 final, 2025/2026 tests.

### 6.1 Decision Tree

中文理解：Decision tree 通过一系列属性 split 做预测。每条 root-to-leaf path 都可以转成 rule。

```text
If A and B and C, then class = yes.
```

优点：可解释、快、适合小模型。缺点：容易过拟合，单棵树不稳定。

### 6.2 CART is Greedy

必背英文：

```text
CART is greedy because at each node it chooses the split that gives the best immediate impurity reduction. It does not look ahead to find the globally optimal tree. After choosing the locally best split, the same procedure is applied recursively to the child nodes.
```

必须包含：

1. at each node
2. best immediate impurity reduction
3. no look-ahead / not globally optimal
4. recursively applied

### 6.3 Decision Tree vs Decision Forest

When is a single tree preferable?

```text
A single decision tree may be preferable when interpretability is more important than predictive accuracy. A tree gives a clear path of decisions, which is useful in contexts such as healthcare, law, or finance where decisions must be explained.

It may also be preferable in low-resource or real-time settings, because a single tree is faster and requires less memory than a forest of many trees.
```

Other acceptable points:

- small dataset
- need for transparent rules
- deployment on embedded devices
- simple baseline

### 6.4 Random Forest and Feature Bagging

Feature bagging:

```text
For each tree, the algorithm samples a random subset of features. For 225 features, a common choice is about sqrt(225) = 15 features per tree. Different trees therefore see different feature subsets.
```

Why useful:

```text
Feature bagging reduces correlation between trees. Without it, many trees may choose the same strong feature near the root and become too similar. Less correlated trees can complement each other, making the ensemble more robust.
```

### 6.5 Naive Bayes

Two naive assumptions:

```text
1. Features are conditionally independent given the class.
2. The contribution of each feature can be estimated separately and combined with the class prior.
```

Spam filtering template:

```text
Naive Bayes estimates whether a message is spam using the prior probability of spam and the likelihood of observed features given the class, such as words or links.
It is called naive because it assumes the features are conditionally independent given the class. This makes learning simple and efficient, but it ignores dependencies between words.
```

If assumptions removed:

```text
Without these assumptions, the model would need to learn joint probabilities among combinations of features, such as how words co-occur given spam or non-spam. This would require much more data because the number of feature combinations is large.
```

---

## Chapter 7. Search, Reinforcement Learning, DQN and MCTS

Sources: `Lecture_Search1.pdf`, `Lecture_Search2.pdf`, `Lecture_AlphaGo.pdf`, 2024 final, exemplar questions.

### 7.1 Search Problem

A search problem consists of:

```text
state space
initial state
actions
transition model / successor function
goal test
action cost
```

Planning as search:

```text
Planning can be viewed as search over possible action sequences. States represent possible situations, actions move between states, and the goal test identifies desired states.
```

### 7.2 BFS vs UCS

```text
Breadth-first search explores the tree level by level, expanding all nodes at a given depth before moving deeper.
Uniform cost search expands the node with the lowest total path cost from the root.
```

Different edge costs:

```text
BFS is not optimal when edge costs differ, because it prioritizes shallow depth rather than path cost.
UCS is optimal when all edge costs are positive, because it always expands the least-cost path first.
```

### 7.3 MCTS and UCB1

UCT uses UCB1 to balance exploitation and exploration.

Exploitation term:

```text
U(n) / N(n)
```

Meaning:

```text
This is the average reward observed from simulations passing through node n. It encourages selecting nodes that have performed well.
```

Exploration term:

```text
sqrt(log(N(parent(n))) / N(n))
```

Meaning:

```text
This gives a bonus to less visited nodes. It encourages the algorithm to explore actions that have not been tried enough.
```

Parameter C:

```text
C controls the balance between exploration and exploitation. A larger C gives more weight to exploration.
```

### 7.4 RL Basics

Pac-Man style answer:

```text
State space: Pac-Man's position, nearby dot positions and ghost positions.
Action space: up, down, left, right.
Policy: a mapping from observed states to action probabilities.
Reward: positive for eating dots, negative for being caught, and possibly a small step penalty.
```

### 7.5 DQN

Two networks:

```text
The online Q-network approximates Q(s,a; theta). It takes the current state as input and outputs Q-values for possible actions. Its parameters are updated during training.

The target network has the same architecture but its parameters are updated less frequently. It provides a more stable target for Q-learning updates and reduces training instability.
```

Bootstrapping:

```text
Bootstrapping means updating an estimate using another current estimate rather than waiting for the final outcome.
In Q-learning, the target r + gamma max_a' Q(s',a') uses the current estimate of future value.
This is more sample-efficient than Monte Carlo methods because learning can happen after each transition. It can also propagate reward information faster, although it may introduce bias.
```

---

## Chapter 8. GA, NEAT and Robotics

Sources: `W6L1_NEAT-2.pdf`, `W6L1_Robots.pdf`, 2024 final, 2025/2026 tests.

### 8.1 Genetic Algorithm

Key components:

```text
initial population
fitness function
selection
crossover
mutation
```

Exam template:

```text
A genetic algorithm searches for solutions using mechanisms inspired by evolution. A population of candidate solutions is evaluated by a fitness function. Fitter individuals are more likely to be selected for reproduction. Crossover combines genes from selected individuals, while mutation introduces random variation.
```

### 8.2 Robot Fitness Function

For walking robot / Big Dog style:

```text
The fitness function should reward the robot for matching the target speed, target direction, and target height. It should also penalize unstable body attitude, such as excessive pitch, yaw, and roll. A high fitness score would be achieved when the robot moves in the desired direction and speed while maintaining stable posture over the simulation.
```

Key terms:

- difference between target and actual speed
- difference between target and actual direction
- difference between target and actual height
- stability: pitch, yaw, roll
- possibly energy efficiency / falling penalty

### 8.3 NEAT

中文理解：NEAT 是用 GA 演化神经网络的算法，不只搜索 weights，也搜索 topology。它从简单网络开始，通过 structural mutation 增加 connection 或 node。

Exam template:

```text
NEAT evolves both the topology and weights of an artificial neural network. Each genome encodes nodes and connections. The algorithm starts with a simple network and gradually complexifies it through mutations such as adding connections or adding nodes. Fitness evaluation selects networks that perform better on the task.
```

Robot application:

```text
NEAT could be used to evolve a controller for a mobile robot. The network would receive sensor inputs such as distances to obstacles, target direction, or body state, and output motor commands. The fitness function could reward reaching the goal, avoiding collisions, moving efficiently, and maintaining stability.
```

Time-consuming aspect:

```text
The most time-consuming part would be designing and tuning the fitness function and training environment. If the fitness function rewards the wrong behaviour, the evolved robot may exploit the simulation without learning the desired task. Many generations may also be needed to find a stable controller.
```

### 8.4 Robot Soccer Strategy

```text
A useful strategy is role-based positioning. Since all robots can access the overhead camera view, each robot can estimate the positions of teammates, opponents, and the ball. The team can assign roles such as attacker, defender, or passer based on the current game situation.
```

Alternative:

```text
A passing strategy can be used. Robots identify suitable passing points based on opponent positions and interception risk, then choose passes that create good attacking opportunities.
```

---

## Chapter 9. SSL, Continual Learning, LLM Platform and AI for Science

Sources: `L-Continual Learning.pdf`, `LectureGraphCast.pdf`, 2024 final.

### 9.1 Self-Supervised Learning

中文理解：SSL 用无标签数据设计 pretext task，让模型学 representation，然后用于 downstream task。

Pretext vs downstream:

```text
A pretext task is an auxiliary task created from unlabeled data to train useful representations, such as predicting masked parts of an input.
A downstream task is the real task of interest, such as classification or detection, where the learned representation is applied.
```

Evaluation:

```text
The downstream task is more important for evaluation because it measures whether the learned representation is useful for the practical task.
```

SSL vs supervised:

```text
Supervised learning uses labeled examples directly for the target task. Self-supervised learning creates supervisory signals from the data itself, so it can use large amounts of unlabeled data.
```

SSL vs unsupervised:

```text
Unsupervised learning often aims to discover structure such as clusters. Self-supervised learning trains on a designed pretext task to learn representations that transfer to downstream tasks.
```

### 9.2 Continual Learning

Definition:

```text
Continual learning is the ability of a model to learn from a sequence of tasks or changing data distributions while retaining knowledge from previous tasks.
```

Catastrophic forgetting:

```text
Catastrophic forgetting occurs when training on a new task causes the model's performance on old tasks to deteriorate.
```

Stability-plasticity:

```text
Plasticity is the ability to learn new information. Stability is the ability to preserve previously learned knowledge. A model that is too plastic forgets old tasks, while a model that is too stable fails to learn new tasks.
```

Replay techniques:

```text
Replay methods reduce catastrophic forgetting by revisiting information from old tasks while learning new tasks. This can be done by storing real examples or generating pseudo-examples.
Replay improves stability because the model is reminded of previous tasks, but it also has trade-offs such as memory cost, privacy concerns, or lower plasticity if too much emphasis is placed on old data.
```

Three categories:

```text
Replay-based: reuse or generate past examples.
Regularisation-based: penalize changes to important parameters.
Architecture-based: allocate or adapt model capacity for different tasks.
```

### 9.3 LLM-Based Hydropower Planning Platform

Use this as a 10-mark technical route template.

```text
First, collect multimodal data relevant to hydropower planning, such as hydrological data, topography, rainfall, environmental impact reports, GIS maps, regulations, and historical planning documents.

Second, preprocess the data. Text documents should be cleaned and converted into structured text. Geographic and numerical data should be aligned with locations and time periods. Domain experts may annotate key entities and relations, such as protected areas, river flow, construction cost, and ecological risk.

Third, choose a suitable base LLM and adapt it to the domain. This could involve continued pretraining on scientific and planning documents, followed by supervised fine-tuning on planning-related tasks.

Fourth, integrate external tools. The platform should connect the LLM with GIS systems, retrieval over documents, and possibly optimization or simulation models, so that answers are grounded in evidence and numerical analysis.

Fifth, build an interface where planners can ask natural-language questions and inspect supporting evidence, maps, and explanations.

Finally, evaluate the system using expert review and task-specific metrics, such as accuracy of site recommendations, compliance with environmental constraints, and usefulness of explanations. Human feedback should be used to improve the model over time.
```

### 9.4 AI Algorithm in Self-Driving Cars

Reusable answer:

```text
One AI algorithm used in self-driving cars is a perception model based on deep neural networks. It processes sensor inputs such as camera images, LiDAR, or radar to detect lanes, vehicles, pedestrians, and traffic signs.
This contributes to autonomous driving by converting raw sensor data into structured information about the environment. The planning system can then use this information to decide safe actions such as braking, lane keeping, or obstacle avoidance.
```

Alternative if asked for SSL:

```text
Self-supervised learning can help autonomous driving by learning useful representations from large amounts of unlabeled driving data. For example, a model may learn motion or scene structure from video, and the learned representation can improve downstream tasks such as object detection or trajectory prediction.
```

---

## Chapter 10. Test-Driven Practice

### 10.1 60-Minute Mid-Test Mock

Do this closed book. Write concise English.

1. Given `(P or Q) -> R` and `not R`, deduce what follows about P and Q. Show steps. [2]
2. Explain why LNN bounds are useful in safety-critical applications. [3]
3. Explain TransE and its scoring function. [3]
4. What does it mean that CART is greedy? [2]
5. Contrast traditional logic and fuzzy logic for: IF STRONG AND HEAVY THEN HAMMER_THROWER. [3]
6. Design a GA fitness function for a walking robot. [3]
7. State whether each is vagueness or uncertainty: "high risk", "alarm but burglary unknown", "almost excellent", "spam from incomplete evidence". [4]

Target: 16/20+.

### 10.2 Final-Style Long Answer Mock

1. DQN uses two neural networks. Name them and explain each. Then explain bootstrapping. [12]
2. Explain Q, K, V in self-attention and why self-attention is useful. [11]
3. Write a technical route for an LLM-based hydropower planning platform. [10]
4. When is a decision tree preferable to a decision forest? Give two aspects. [10]
5. Discuss replay techniques in continual learning and the stability-plasticity trade-off. [10]

Target: 每题至少写 definition + mechanism + advantage/example。

### 10.3 Marking Checklist

Before submitting an answer, check:

- Did I define the concept?
- Did I explain mechanism, not just name it?
- Did I give an example if the question asks application?
- Did I mention trade-off if the topic naturally has one?
- Did I use plain English?
- Did I avoid unsupported reverse implication?

---

## Chapter 11. Last-Day Templates

Memorize these exactly enough to reproduce in your own words.

### DQN

```text
The online Q-network approximates Q(s,a) and is updated during training. The target network has the same architecture but is updated less frequently, providing stable targets for Q-value updates. Bootstrapping means updating an estimate using another estimate, such as r + gamma max Q(s',a'), rather than waiting for the final return.
```

### Self-Attention

```text
Each input is projected into a query, key, and value vector. Queries are compared with keys to decide attention weights, and these weights are used to combine values. Self-attention is useful because all tokens can attend to all other tokens directly and the computation can be parallelized.
```

### CART

```text
CART is greedy because it chooses the locally best split at each node, usually the split with the largest impurity reduction. It does not look ahead to find the globally optimal tree.
```

### TransE

```text
TransE represents entities and relations as vectors. For a true triple (h,r,t), the relation should translate the head close to the tail, so h + r is approximately t. A smaller distance ||h + r - t|| means the triple is more plausible.
```

### Fuzzy Logic

```text
Fuzzy logic allows truth values or membership degrees in [0,1]. It is useful for vague concepts with blurry boundaries, such as high risk or strong. This is different from probability, which represents uncertainty about which state of the world is true.
```

### Continual Learning

```text
Continual learning aims to learn from a sequence of tasks while retaining old knowledge. Replay methods reduce catastrophic forgetting by reusing or generating examples from previous tasks. This improves stability, but too much focus on old tasks can reduce plasticity for learning new tasks.
```

### Decision Tree vs Forest

```text
A single decision tree is preferable when interpretability is important because it gives a clear decision path. It can also be preferable in low-resource or real-time settings because it is faster and smaller than a forest.
```

### Naive Bayes

```text
Naive Bayes is naive because it assumes features are conditionally independent given the class. This makes training efficient, but without this assumption the model would need to estimate joint probabilities over combinations of features, requiring much more data.
```

---

## Chapter 12. 7-Day Checklist

### Day 1

- [ ] Can explain `P -> Q` truth table.
- [ ] Can apply modus tollens.
- [ ] Can translate `not all` using FOL.
- [ ] Can answer LNN bounds question.

### Day 2

- [ ] Can define KR.
- [ ] Can explain KG embeddings.
- [ ] Can write TransE formula.
- [ ] Can explain CART greedy.

### Day 3

- [ ] Can contrast fuzzy and traditional logic.
- [ ] Can distinguish vagueness and uncertainty.
- [ ] Can explain feature bagging.
- [ ] Can explain Naive Bayes assumptions.

### Day 4

- [ ] Can compare BFS and UCS.
- [ ] Can explain UCB1 exploitation/exploration.
- [ ] Can define state/action/policy/reward.
- [ ] Can write DQN network + bootstrapping answer.

### Day 5

- [ ] Can list GA components.
- [ ] Can design robot fitness function.
- [ ] Can explain NEAT topology + weights.
- [ ] Can answer robot soccer strategy.

### Day 6

- [ ] Can explain SSL pretext/downstream.
- [ ] Can compare SSL with supervised/unsupervised learning.
- [ ] Can explain catastrophic forgetting.
- [ ] Can write replay + stability-plasticity answer.
- [ ] Can write LLM hydropower route.

### Day 7

- [ ] Finished one 60-minute mock.
- [ ] Rewrote all wrong answers.
- [ ] Memorized Chapter 11 templates.
- [ ] Can answer each A-level topic in 30 seconds.

---

## Appendix A. Local File Index / 本地资料索引

Use this index when you want to check the original PDFs. For scoring efficiency, read the guide first, then use the source file only when you need more context. In the deployed site, these files are published under `slides/`.

| Local file | Use for |
|---|---|
| `slides/W2L1_SymbolicLogic_v2.pdf` | Chapter 3: propositional logic, FOL, implication |
| `slides/W2L2_LogicNeuralNetworks_v3.pdf` | Chapter 4: LNN, differentiable logic, soft truth values |
| `slides/W3L1_KG-2.pdf` | Chapter 5: knowledge representation basics |
| `slides/W3L2_KG_for_AI-2.pdf` | Chapter 5: KG embeddings, KG inference, TransE-style answers |
| `slides/W4L1_MYCIN-2.pdf` | Rule-based systems and backward chaining context |
| `slides/W4L2_Decision_tree_and_ensemble.pdf` | Chapter 6: decision trees, CART, forests, bagging |
| `slides/W5L1_Soft_Computing-1.pdf` | Chapter 4 and 6: fuzzy logic, Naive Bayes, vagueness vs uncertainty |
| `slides/W6L1_NEAT-2.pdf` | Chapter 8: GA and NEAT |
| `slides/W6L1_Robots.pdf` | Chapter 8 and 9: robotics application questions |
| `slides/Lecture_Search1.pdf` | Chapter 7: search problem, BFS/UCS, planning agents |
| `slides/Lecture_Search2.pdf` | Chapter 7: informed/adversarial search context |
| `slides/Lecture_AlphaGo.pdf` | Chapter 7: MCTS/UCT/AlphaGo application context |
| `slides/L-Continual Learning.pdf` | Chapter 9: continual learning, replay, stability-plasticity |
| `slides/LectureGraphCast.pdf` | Chapter 9: AI for science application framing |
| `slides/Test_2024/COMPSCI713_S1_2024.pdf` | Final-style long-answer practice |
| `slides/Test_2024/COMPSCI713_S1_2024.txt` | Existing answer notes for 2024 final topics |
| `slides/Test_2024/Examplar Questions Thomas_with answers.pdf` | Marking style and sample short-answer wording |
| `slides/Test_2024/MidTest/COMPSC713_Test_S12025.pdf` | Actual mid-test question style |
| `slides/Test_2024/MidTest/COMPSC713_Test_Ans_S12025.pdf` | Actual mid-test answer style |
| `slides/Test_2024/MidTest/COMPSC713_Sample_Test_S12026.pdf` | Closest 2026 sample test style |
| `slides/Test_2024/MidTest/COMPSC713_Sample_Test_Ans_S12026.pdf` | Closest 2026 sample answers |

## Appendix B. How To Convert This To Printed Notes

If the test allows one double-sided handwritten page, compress the guide into this layout:

Front side:

- Logic: implication table, De Morgan, FOL templates
- LNN/Fuzzy: bounds, threshold, vagueness vs uncertainty
- KG/TransE: h + r approx t, scoring function
- CART/Forest/NB: greedy, bagging, NB assumptions

Back side:

- Search/RL: BFS vs UCS, UCB1 terms, state/action/policy/reward
- DQN: online network, target network, bootstrapping
- GA/NEAT/Robots: fitness terms, topology + weights
- SSL/CL/LLM route: pretext/downstream, replay, stability-plasticity, 6-step platform route
