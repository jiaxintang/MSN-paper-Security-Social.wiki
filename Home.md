# Welcome to the MSN-paper-Security/Social wiki!

## 例：2020-10-30

### I know you’ll be back: Interpretable new user clustering and churn prediction on a mobile social application. 
#### Carl Yang, Xiaolin Shi, Jie Luo, and Jiawei Han. In Proc. of KDD 2018

* 用户聚类对于user churn prediction的帮助
* ClusChurn，两阶段框架      
   - 首先进行用户聚类，且对于聚类的用户类型的解释也十分合理
   - 基于用户聚类的Parallel sub-LSTM模型
* 构建sub-LSTM对于提升性能有很大的提升（基于我们的数据可以提高10%）
* 文章的写作很具有逻辑，每一个challenge都有一个对应的解决方法或者对应点。

## 2020-11-08

### ML-Leaks: Model and Data Independent Membership Inference Attacks and Defenses on Machine Learning Models
#### Ahmed Salem, Yang Zhang, Mathias Humbert, Pascal Berrang, Mario Fritz, Michael Backes, in Proc. of NDSS 2019

* 研究machine learning模型中的membership inference攻击与防御问题
* membership inference：成员推理，在本文中的应用场景是给定训练模型，判断某条数据是否属于该模型的训练集
* 本文主要基于shokiri等学者的工作[Membership Inference Attacks Against Machine Learning Models, in Proceedings of the 2017 IEEE Symposium on Security and Privacy (S&P)]，对他们提出的模型进行了简化和优化：
   - 攻击模型1: 简化shadow model与attack model的个数
   - 攻击模型2: 简化对于数据集的要求：target model与shadow model训练时数据集分布可不相同
   - 攻击模型3: 去掉shadow model与attack model的训练，直接用不同数据集在target model上的输出向量进行聚类（无监督分类）
* 设计了防御模型抵御该攻击，主要思想是减少target model的overfitting程度
* 本文的实验非常丰富，结果在某些数据集上表现较好，但总体来说，attack model的表现完全依托于target model训练时的overfitting程度


## 2020-11-15

### DETERRENT: Knowledge Guided Graph Attention Network for Detecting Healthcare Misinformation
#### Limeng Cui, Haeseung Seo, Maryam Tabar, Fenglong Ma, Suhang Wang, and Dongwon Lee. In Proc. of KDD 2020

* 通过图注意力网络将医疗知识图谱中的信息引入到 healthcare misinformation detection中，提出了方法名为DETERRENT
* healthcare misinformation detection问题定义: 给定healthcare article set和对应的正确与否的label，以medical knowledge graph作为辅助信息，学习预测article是否为假的函数，需要高准确性和可解释性。
* DETERRENT：
  - Information Propagation Net：将medical knowledge graph和article-entity bipartite graph看成统一的关系图，利用R-GCN+attention学习article embedding，其中negative relations的影响通过BPR loss来减小。
  - Knowledge Guided Embedding Layers：用BiGRU对article进行编码，在attention阶段加入了上步学习到的article embedding。
  - Model Prediction：article vector通过softmax layer得到虚假的概率。
* 实验利用medical knowledge graph-KnowLife和爬取的Diabetes和Cancer文章数据集，证明了方法引入知识图谱的信息和利用attention能提高准确度和可解释性。


## 2020-11-22

### Are anonymity-seekers just like everybody else? An analysis of contributions to Wikipedia from Tor 
#### Chau Tran, Kaylea Champion, Andrea Forte, Benjamin Mako Hill, Rachel Greenstadt. In Proc. of S&P 2020

* 研究Wikipedia中Tor用户的贡献（编辑页面）特点，与其他三类用户（未登陆用户、首次注册登陆用户、登陆用户）进行对比。
* Wikipedia禁止Tor用户对页面进行编辑，但作者发现其禁止策略存在漏洞，并收集了从2007年至2018年期间所有Tor用户的编辑，评价其编辑质量，评价指标为：（1）被回滚率；（2）回滚行为次数；（3）persistent token revisions （PTRs）；（4）人工标注。
* Wikipedia提供了机器学习工具ORES评价编辑质量，作者通过与人工标注的结果的对比发现该工具的评价结果不太准确。
* 其他重要结论：
  - Wikipedia2013年之前的禁止策略漏洞较大，逃过拦截的Tor用户编辑较多；2013后禁止策略较严格。
  - Tor用户倾向于对有争议的话题进行编辑（如：政治、宗教等）。
  - Tor用户由于无固定IP地址可能会破坏Wikipedia的3RR政策，参与“edit wars”，反复回滚编辑。
* 论文中的对比分析非常详细，提出的文档量化评价策略可被参考，例如PTR；当数据集质量不高时，可以学习论文的处理方法，选择其中质量较高的部分进行重点分析，其他部分简单分析一下是否符合重要结论。
* 论文中人工标注的部分对采样数量等进行了统计学的计算，具有较强的科学合理性。


## 2020-11-29

### Curb-GAN: Conditional Urban Traffic Estimation through Spatio-Temporal Generative Adversarial Networks
#### Yingxue Zhang, Yanhua Li, Xun Zhou, Xiangnan Kong, and Jun Luo. KDD, 2020

* 论文提出了一个城市交通预测模型，模型输入为预期的demand，输出为预测的交通分布。
* 模型主要的挑战是：
  - travel demand会极大地影响交通分布
  - 交通网络需要考虑空间自关联，某地的交通状况很可能会影响周边的交通
  - 交通网络需要考虑时间自关联，某地的交通状况很可能受该地先前交通情况的影响
* 模型的解决方法：
  - 使用conditional GAN，将demand视为条件，输入到模型中
  - 使用Dynamic Convolutional Layer处理空间信息（其中的traffic correlation矩阵可以过滤出形状大小不一的区域）
  - 使用Self-Attention Mechanism处理时间信息（使用Multi-head Self-Attention处理数据，可以获得更多的有效信息）
* 论文使用GAN来训练模型，分辨器将生成器的输出与真实值作比较，生成器不断修改参数使输出与真实值接近，从而达到输入预期demand输出的预计distribution与未来的真实值接近的效果。
* 为了使模型结果更准确，模型输入时引入了noise，模型中添加了batch norm、add&norm的步骤。


## 2020-12-06
### Automatic Uncovering of Hidden Behaviors From Input Validation in Mobile Apps
#### Qingchuan Zhao, Chaoshun Zuo, Brendan Dolan-Gavitt, Giancarlo Pellegrino, Zhiqiang Lin. In Proc. of S&P 2020

* 论文主要研究在安卓app中存在的基于输入验证的隐藏行为发现问题，提出分析工具INPUTSCOPE
* INPUTSCOPE:
  - Input Validation Detection：使用静态污点分析的FlowDroid工具，以Java的输入与字符串比对API作为source和sink。
  - Compared Content Resolution：使用静态反向切片判断用于与输入比对的字符串的生成方式，使用LeakScope工具进行字符串值的分析。
  - Comparison Context Recovery：将发现的输入验证过程按照用户输入在一个方法中被验证的次数（1 or 多）和验证可能取用的结果分支数（2 or 多）分类为1-2、多-2和多对多三种模式。
  - Secrets Uncovering：根据设置的策略将上一步得到的模式分类为具体的隐藏行为，并对输入的apk生成分析报告。
* 实验部分使用了来自Google Play、百度市场和三星电子预装软件的共150,000安卓app进行测试，对得到的各类隐藏行为抽样的一部分app进行具体的行为目的分析，并对总的数据集抽样了70个app手工验证后得到INPUTSCOPE的AUC为87.14%

## 2020-12-27
### Malicious Attacks against Deep Reinforcement Learning Interpretations
#### Mengdi Huai, Jianhui Sun, Renqin Cai, Liuyi Yao, Aidong Zhang. In KDD 2020

* 论文提出了对于深度强化学习（DRL）可解释性方法的两种模型
* Adversarial Attack
  - 测试阶段篡改输入state，使DRL输出和原先不一样的action，解释性方法不突出篡改部分。
  - 先求出对单个state篡改的值δ，再计算修改哪些states（Q值方差较小的state）。
  - 尽可能不影响最终的累积奖励值。
* Model Poisoning Attack
  - 训练阶段对模型参数进行攻击。
  - 尽可能保证模型的性能不变，即保留原目标方程
  - 尽可能欺骗解释性方法，即最小化原来解释性方法求出重要性最大的k的特征的重要性
* 实验部分使用DQN和A3C两种经典的DRL模型针对三种游戏，分析了攻击模型的有效性和不易被解释性方法识别的效果
* 论文的理论性较强，使用公式对模型和一些想法进行包装并简单证明，但实验部分使用的baseline较简单



## 2021-1-5
### Heterogeneous Graph Attention Network
#### Xiao Wang, Houye Ji, Chuan Shi, Bai Wang, Peng Cui, P. Yu, Yanfang Ye. In WWW 2019

* 论文提出了对于适用于异质图嵌入的学习模型HAN，是一个端到端的模型。
* Type-specific transformation matrix: 将不同类型的节点的特征向量映射到同一特征维度空间中。
* Hierarchical Attention Structure
  - Node-level attention: 在一条meta-path下，学习不同的meta-path based neighbors对target node的不同重要性，对邻居节点进行聚合得到semantic-specific node embedding。
  - Semantic-level attention：学习不同meta-path的重要性，fuse不同semantic-specific node embedding得到target node的final embedding，用于下游预测任务。
* 实验选取了多种baseline，包括浅层图嵌入方法DeepWalk, ESim, metapath2vec, HERec(后三种适用于异构图), GCN, GAT, HAN和它的两个变体。
  - 多分类实验
  - 聚类实验
* 选取了两个case来论证node-level attention和semantic-level attention能找出有用的node和meta-path。


## 2021-1-12
### A Security Analysis of the Facebook Ad Library
#### Laura Edelson, Tobias Lauinger, and Damon McCoy. S&P, 2020.

* 论文主要内容：提出了一套方法对Facebook的广告库进行了包含和公开方面的安全审计，对Facebook广告库的缺点提出了改进措施。
* 方法框架主要分为五个部分：数据收集、伦理性考量、不可检索的广告和时间的一致性、字符串公开审计、未声明的协调行为。
* 数据收集部分的数据来源为Facebook广告库报告和API搜索。
* 不可检索的广告部分指出由于Facebook广告库API的漏洞、广告包含政策的更改具有追溯性、广告因广告商纠纷而被删除，有部分广告无法被检索到。
* 字符串公开审计部分目的是告知用户谁为他们正在展示的广告付费，也允许第三方对政治广告进行审计。这部分从丢失的公共字符串、了解运行未公开广告的页面、消除歧义披露字符串、从公开字符串中检索信息这五个角度描述了字符串公开审计的工作。
* 未声明的协调行为使用了simhash算法，将出现在至少两个页面上的内容相似的广告聚集在一起，并使用至少两种不同的disclosure，进一步将结果限制为重复行为，只考虑在至少三个独立实例中宣传相似内容的页面之间的协调。
* 本文主要聚焦了独立第三方在Facebook部署的公开的政治广告透明度系统进行外部审计的过程，确认公开政治广告透明度系统的有效性和透明度，对Facebook提出了建议。


## 2021-1-17
### Privacy Risks of General-Purpose Language Models
#### Xudong Pan, Mi Zhang, Shouling Ji, Min Yang. In Proc. of S&P 2020

* 论文主要研究了通用语言模型，如Google的BERT，存在的隐私风险，提出了两种可行的攻击模型和四种防御方法。
* 通用攻击步骤：
  1. 构建一个外部语料库，使用公开算法P提取标签
  2. 使用外部语料库的每个句子查询预训练的语言模型，获得输出的嵌入
  3. 将外部语料库的嵌入和提取的标签相结合，训练一个攻击模型
  4. 使用攻击模型从目标嵌入中推断出敏感信息
* 模式重构攻击：假设攻击者知道明文的构成规则，目的是恢复明文中的特定片段。
* 关键字推断攻击：目标是推断某个关键字是否被包含在嵌入的原文本中
  - 白盒攻击：假设攻击者能获得一个与语言模型的训练集同分布的影子语料库。
  - 黑盒攻击：假设攻击者只能获得嵌入这一个信息，从互联网上爬取外部语料库。
* 防御方法：
  1. 在嵌入的每个坐标上使用浮点舍入进行模糊处理
  2. 使用拉普拉斯分布中的样本对嵌入进行坐标扰动
  3. 隐私保护映射
  4. 从通用语句嵌入空间中投影出编码关键字出现的不需要的子空间
* 本文主要在8个普遍使用的预训练语言模型上实施了三种攻击手段，证实了这些模型存在隐私风险并提出了可能的防御手法。但是实验证明对于预训练语言模型的隐私保护会造成模型效果的不可避免的下降。


## 2021-1-24
### GPT-GNN: Generative Pre-Training of Graph Neural Networks
#### Ziniu Hu, Yuxiao Dong, Kuansan Wang, Kai-Wei Chang, and Yizhou Sun. In KDD 2020

* 论文主要内容：提出了类似NLP和CV中常用的Generative pre-training的在GNN中的版本
* 设计了两个无监督（或者说自监督）的graph generation任务来训练预训练模型
  * Attribute Generation：根据已知的边，生成一个节点的属性，例如论文的标题
  *  Edge Generation：根据已知的边和节点的属性，生成节点被遮盖的边
* 通过把节点分组的方法做到同时对两个任务进行训练，针对大规模的图优化负采样机制
* 在两个大规模的数据集上进行了实验，Open Academic Graph (OAG)和Amazon recommendation data
  * 证明了预训练+fine-tuning的方法对少标签的问题是非常有用的，其他方法（GAE，Graph SAGE和Graph Infomax）也都对性能有提升
  * 本文提出的方法是预训练方法中最有效的，能提升性能9.1%
  * GPT-GNN只用了20%的label就超过了没有预训练的模型所能达到的最高性能

## 2021-1-31
### NetTrans: Neural Cross-Network Transformation
#### Si Zhang, Hanghang Tong, Yinglong Xia, Liang Xiong, and Jiejun Xu

* 论文提出了一种交叉网络转换的神经网络模型，用来实现多网络的节点对齐和跨层依赖推理问题。
* 模型的主要思想是通过Encoder-Decoder结构将源网络转化为目标网络，源网络和目标网络在粗分辨率上具有相同的隐特征。
  * Encoder：粗化分辨率，通过self-attention获取重要性较高的supernode并使用Gumbel softmax提取其他node和supernode之间的关联。
  * Decoder：还原为目标网络，根据Decoder上一层和Encoder的对应层获取本层的隐特征。
  * loss function：由三部分组成，网络结构（邻接矩阵）和目标网络距离最小化、节点属性和目标网络节点属性距离最小化、已知的节点关联的隐特征尽可能相近。
* 论文的实验部分测试了节点对齐和社交推荐两个任务，模型效果均比已有方法好，消融实验实验简单模型分别代替Encoder和Decoder。
* 论文的公式化表述较复杂，推理严格，此外可参考论文中的作图。



## 2021-2-7
### Modeling Users’ Behavior Sequences with Hierarchical Explainable Network for Cross-domain Fraud Detection
#### Yongchun Zhu, Dongbo Xi, Bowen Song, Fuzhen Zhuang, Shuai Chen, Xi Gu and Qing He. WWW 2020.
* 论文提出了一种分层可解释网络（HEN）基于用户的行为序列来进行欺诈检测，并进一步提出了一个通用框架利用迁移学习来实现跨站欺诈检测。该模型可以很好地利用行为序列内在的信息关联，并未最后预测的结果提供了可解释性。
* HEN包含了以下两部分：
  * Field-level extractor：提取每个行为事件各个field的特征生成了每个事件的表示向量。
  * Behavior sequence extractor：利用注意力机制来学习同一条序列不同事件的重要性分数，并加权求和得到整条序列的表示向量。
* 跨站欺诈检测的通用框架利用每个domain各自的序列特征，domain之间共享的特征来分别计算各个domain的注意力分数，并利用class-aware欧氏距离来对两个domain的特征进行对齐。
* 最后的loss包含分类的loss（negative log-likelihood）和domain调整的loss（class-aware欧氏距离）。
* 实验部分论文使用了来自四个城市的数据，并对比了4个baseline，评价指标定义了SPAUC，同时衡量了recall和auc。


## 2021-2-14
### Automatically Detecting Bystanders in Photos to Reduce Privacy Risks
#### Rakibul Hasan, David Crandall, Mario Fritz, Apu Kapadia

* 论文主要内容：提出了一种用于识别区分照片中主体和旁观者身份的模型，用以补充现有的关于保护旁观者隐私的策略框架。
* Step 1：通过survey的形式获得数据集中识别的ground truth和人类推断的理由，并将理由和一些视觉的特征量化联系起来
* Step 2：测量与人类推理相关的视觉特征的预测能力并选择一个不相关的子集作为后续模型的特征
* Step 3：用不同的方法建立模型并以实验结果确定最终的模型
  1. 逻辑回归模型。直接使用图像作为特征 or 使用特征：照片中的人数，每个人的大小和位置
  2. 微调ResNet50。将最终层替换为具有sigmoid激活函数的全连接层。
  3. 使用特征代理训练：1) 直接使用代理特征训练 2) 用代理特征训的回归模型输出的特征的预测值训练
     - 使用ResNet50的倒数第二层作为人类相关特征的代理
     - 使用OpenPose的输出的置信度作为人体姿势相关特征的代理
     - 使用经过人脸检测模型 -> 面部表情识别模型得到的情绪的概率值作为情绪特征的代理
* Step 4：将Step 3最终确定的模型与人类推理相比较，并实验在其它数据集上以证明其可推广性


## 2021-1-24
### The Pod People: Understanding Manipulation of Social Media Popularity via Reciprocity Abuse
#### Janith Weerasinghe, Bailey Flanigan, Aviel Stein, Damon McCoy, and Rachel Greenstadt. In WWW 2020

* 论文主要内容：研究了Instagram的pod group用户行为，并建立了机器学习模型进行分类预测
* 数据收集：收集了432个pod group，和来自11万用户的180万相关推文
* 数据分析：对收集到的数据进行了分析
  * pod行为在过去几年显著增加
  * pod行为可以有效提高其他non-pod推文得到的真实互动数，平均有5倍提升
  * pod行为对OSN是有威胁的，因为这个方法可以在短时间内获得很大的影响力
* 分类预测：尝试建立机器学习模型进行检测
  * 因为没有全集的数据，把pod or non-pod的分类问题转变为了pod or average的问题
  * 选择了基于互动数、评论的时间序列信息、评论内容三类特征
  * 随机森林效果最好，得到了超过0.8的F1和超过0.9的AUC


## 2021-2-28
### Dual Sequential Prediction Models Linking Sequential Recommendation and Information Dissemination. 
#### Qitian Wu, Yirui Gao, Xiaofeng Gao, Paul Weng, Guihai Chen. 2019 KDD

* 现如今推荐系统存在两大类派别：一是序列推荐，以用户为中心通过输入一系列的item序列，预测候选item的点击概率；二是信息传播，以物品为中心通过输入一系列被影响的用户序列，推测候选用户被影响的概率。二者都存在一个不足，以用户（物品）为中心的模型忽视了物品（用户）的动态变化。
* 文章提出了DEEMS模型，模型的流程主要是：
  * 在以用户为中心的模型被训练的一轮中，一个用户u和一个项目i之间的观察交互被采样，该模型预测一个代表基于用户u的历史发生交互的概率的分数，即P(click | (u, i), Iu)。将相同的样本输入到以项目为中心的模型，该模型提供分数P(click | (u, i), Ui)。后一个预测分数被当作“标签”，用来计算两个分数之间的差异(称为“对冲损失”)，作为反馈来训练以用户为中心的模型。然后，在下一轮中，他们交换角色，重复类似的过程来训练以项目为中心的模型。利用该方案，对偶模型相互补偿，信息交换达到一致。
* DEEMS模型有以下两大创新点：
  * 1.使用了以用户为中心的模型和以商品为中心的模型，组成双序列预测模型。可以有效利用用户侧和物品侧两侧的信息。
  * 2.文章引入对冲损失。避免了局部优化，同时帮助模型更好的区分未被识别的正样本和未被识别的负样本。
  * 同时模型可以根据参数需求使用不同的序列预测单元，有很好的自主选择性。

## 2021-3-7
### HiTANet: Hierarchical Time-Aware Attention Networks for Risk Prediction on Electronic Health Records
#### Junyu Luo, Muchao Ye, Cao Xiao, Fenglong Ma

* 论文提出了一种分层时间感知的注意力模型（HiTANet）以根据历史电子健康记录数据进行疾病风险预测，文章根据电子健康数据的特点对传统的注意力机制进行了利用和改进，基于现实疾病数据集中的实验证明了模型的有效性。
* HiTANet模型主要分为三部分：
  * 局部级别的访问分析：将诊断信息和时间信息结合，使用Tranformer获得每次访问的隐特征和局部注意力权重，并获得综合隐特征；
  * 全局级别的综合分析：使用综合隐特征作为query，时间信息作为key，获得每次访问的全局注意力权重；
  * 动态注意力融合：根据综合隐特征对两种注意力权重进行结合。
* 论文在对实验结果和baseline的对比进行分析时，对于每一点结论都给出了医学上对应的解释。
* 论文为注意力权重进行了可解释性分析，去除注意力权重较大的访问并比较前后的结果，证明了注意力权重的大小可以表明该次访问的诊断记录与某种疾病之间的关联。
* 论文的缺点是在介绍模型时很多地方都直接给出了对应的算法和公式，并没有说明这样做的理由或对其合理性进行解释。


## 2021-3-13
### Robust Spammer Detection by Nash Reinforcement Learning
#### Yingtong Dou, Guixiang Ma, Philip S. Yu, Sihong Xie. KDD, 2020.

* 基于电商平台水军评论泛滥，水军攻击策略多样且复杂的现状，论文提出了一种博弈模型，通过水军攻击（spammers attack）和水军检测（defender detectors）这两个过程的不断博弈，得到一个具有鲁棒性的水军检测策略。论文同时还提出了一种新型的检测指标——Practical Effect，作为博弈过程的衡量指标。然后在三个数据集上进行实验，证明了多种检测器组合的模型的有效性。
* 模型运行主要步骤：
  * 1.执行水军攻击策略，对商品添加水军评论。
  * 2.移除检测器探测出来的水军评论。
  * 3.计算剩余未检测出的水军评论的practical effect。
  * 4.使用多臂老虎机计算水军攻击（spammers attack）的最佳权重（权重），使用随机梯度下降算法计算水军检测（defender detectors）的最佳策略（权重）。
  * 5.重复1-4，直至攻击策略、防守策略达到稳定，此时可以得到具有鲁棒性的有效的检测器组合策略。
* 论文提出了五种常见的水军攻击方法：IncBP(MRF-based), IncDS(Dense-graph-based), IncPR(Behavior-based), Random(randomly), Singleton(new accounts)。
* 论文提出了五种检测器用于检测水军攻击：GANG(MRF-based), SpEagle(MRF-base), fBox(SVD-base), Fraudar(Dense-block-based), Prior(Behavior-based)。


## 2021-3-20
### Learning to Match Jobs with Resumes from Sparse Interaction Data using Multi-View Co-Teaching Network
#### Shuqing Bian, Xu Chen, Wayne Xin Zhao, Kun Zhou, Yupeng Hou, Yang Song, Tao Zhang and Ji-Rong Wen. CIKM, 2020.

* 论文提出了一种能实现岗位-简历自动匹配的多视图互学网络（Multi-View Co-Teaching Network），解决了现实中数据集稀疏和数据标签噪声大这两大问题。该网络利用岗位和简历的交互关系构建了关系图，学习图中潜在的联系来解决数据集稀疏的问题。通过co-teaching机制让两个子模型的表示互相学习来结果数据标签噪声大的问题。
* 该网络主要由三部分组成：
  * 基于文本的匹配模型：将岗位的招聘信息和简历看成文档，利用BERT对句进行编码，利用Transformer对句子编码生成文档的表示，然后计算两者的匹配度。
  * 基于关系的匹配模型：根据关键词、类别、历史接收情构建岗位-简历的关系图，利用R-GCN学习两种节点的表示，然后计算两者的匹配度。
  * co-teaching机制：让两个子模型共享学习到的向量，实现数据增强和表示增强。
* 论文用BOSS直聘的数据集进行了实验，与8个baseline进行了对比。
* 论文最后进行了案例分析，来证明co-teaching机制的有效性。


## 2021-3-27
### Event Detection on Microposts: a Comparison of Four Approaches
#### Akansha Bhardwaj, Albert Blarer, Philippe Cudr´e-Mauroux, Vincent Lenders, Boris Motik, Axel Tanner, and Alberto Tonon

* 由于推特数据数量多，种类复杂，碎片化，并且未注册的用户也可以进行浏览。论文对基于推特的微博数据进行事件监测，并对比了四种方法。最后用精度和相对召回率进行评估。
* 基线方法：PSQ，第二种查询扩展方法TQE，文章重新定义了Metzler et al的算法。
* Embedding方法：为了能让模型在推特数据上有更好的表现，文章提出了新的Word2Vec模型进行查询扩展。
* 文章提出Arma Tweet方法：分为语义分析和事件检测阶段
  * 语义分析阶段：
  首先将三元组转换为四边形（链接DBpedia和WordNet知识库）
  其次再进一步将四边形转换为知识图
* 论文之后的工作：将关键字法和Arma Tweet方法相结合能提高召回率，且不降低精度。


## 2021-4-5
### UPON: User Profile Transferring across Networks
#### Mengting Diao, Zhongbao Zhang, Sen Su, Shuai Gao, Huafeng Cao

* 论文提出了一种使用迁移学习的用户画像获取模型（User Profile transferring acrOss Networks， UPON），利用了源社交网络之间和目标社交网络之间的用户依赖，从而使得对于目标网络的要求较低。
* UPON模型主要分为两部分：
  * 一种基于图卷积神经网络的特性感知的领域注意力模型（GCN-CDAM）：用户embedding层使用两个GCN获取源和网络中每个用户节点综合了特征和关系的嵌入，特性感知的域内注意力层使用多头自注意力机制提取同一个社交网络内的用户依赖，特性感知的域间注意力层结合两个社交网络的特征。
  * 一种双领域加权对抗学习模型（DWAL）：生成器为GCN-CDAM，鉴别器为鉴别两个节点是否属于同一个社交网络，使得生成的嵌入符合源和目标两个社交网络的域。
* 本篇论文的研究方法、模型设计、实验设计以及写作风格都较常规，但解决的问题较新颖，且引入了GAN。
* 论文的模型设计中每一步都说明了具体意义，以及使用该模块的原因，但是一些细节解释不太清晰。


## 2021-4-18
### Sequential Recommendation with Self-Attentive Multi-Adversarial Network
#### Ruiyang Ren, Zhaoyang Liu, Yaliang Li, Wayne Xin Zhao, Hui Wang. SIGIR, 2020.

* 该论文针对顺序推荐提出了多因素生成对抗网络（MFGAN），MFGAN主要由两部分组成：基于transformer的生成器，多因素辨别器。
* 生成器有三层部件组成：embedding层、self-attention层、预测层。
  * embedding层：预先设置好所有item的嵌入矩阵，从这个矩阵中获取序列中item的embedding，然后加上位置矩阵，增强item的表征。
  * self-attention层就是传统的多头自注意网络，同时还加上了point-wise-feed-forward非线性处理。
  * 预测层使用的是softmax。
* 辨别器由两部分组成：embedding层、self-attention层、预测层。
  * embedding层：先离散化的可能值因素分成几个bin,然后为每个bin设置一个独特的嵌入向量,最后得出𝑪𝑗使用查找操作连接embedding。
  * self-attention层：采用了一个相对较弱的结构，只有一个自我注意块，以避免鉴别器过于强大而不能向生成器发送适合的反馈的情况。
  * 预测层使用MLP。
* 实验结果证明了多因素的有效性，同时也展示了使用解耦多因素的方式可以更直观地看到每个因素对预测的影响。
* 论文有一点不太好，没有在论文introduction中给出实际场景，读起来有点迷糊。

## 2021-4-24
### Understanding WeChat User Preferences and “Wow” Diffusion
#### Fanjin Zhang, Jie Tang*, Fellow, IEEE, Xueyi Liu, Zhenyu Hou, Yuxiao Dong, Jing Zhang, Xiao Liu, Ruobing Xie, Kai Zhuang, Xu Zhang, Leyu Lin, and Philip S. Yu, Fellow, IEEE
* 本文提出了一种统一模型DiffuseGNN来预测用户在微信热门故事功能中的Wow和Click行为
* 并且对基于GNN的信息扩散模型进行了优化，提出基于GAT和点注意的GNN模型，考虑到了节点之间的交互
* 论文还考虑了二阶特征交互，适应于微信本地化社交的场景，通过图形过滤器进行特征平滑
* 本文的预测结果和另外的9种分类模型相比，效果显著。并且还将模型运用至微博数据，来测试模型的泛化能力

## 2021-5-1
### TGCN: Tag Graph Convolutional Network for Tag-Aware Recommendation
#### Bo Chen, Wei Guo, Ruiming Tang, Xin Xin, Yue Ding, Xiuqiang He, Dong Wang. CIKM, 2020.

* 该论文针对社会标签系统中图中标签稀疏、标签有歧义、标签冗余的三个问题提出了TGCN，同时这个模型也解决了Tag-Aware推荐系统的三大挑战：聚合异构邻居节点、建模特征交互、获取语义信息。
  * 针对聚合异构邻居节点，论文采用类型感知的邻居采样和聚合操作来学习特定类型的邻居表示。随机均匀抽样一组节点类型为𝑘的固定大小的邻域集合作为集合。使用邻居节点j本身的embedding，中心节点v的embedding，边的权值w的embedding，得到attention评分，然后使用softmax进行归一化，得到attention权重。
  * 针对建模特征交互，论文提出了类别层面的注意力机制。为了更好的结合三种类型的信息，区分不同类型的信息的重要性，本文采用了注意力机制处理处理类别信息。计算出三种类型的权值后，将其拼接成3×d的矩阵。使用水平卷积和垂直卷积的方式来对Mv进行特征抽取，垂直卷积提取每个维度上的局部特征，作为一个多头特征提取器学习多方面位级特征交互，横向卷积与每一个连续的h邻域表示相互作用，捕获不同类型表示之间的h阶向量级特征相互作用。通过堆叠多个信息传播层，探索CTG固有的高阶连通性，并获得表达节点表征。
  * 针对获取语义信息，论文提出了TransTag正则方法。基本语义不能通过图卷积很好地建模。为了捕获user-item-tag三元组中的语义，识别用户的实质偏好并解决挑战C3，论文提出了TransTag正则化功能。它定义为训练集中<u, i, t>物品e𝑖的嵌入与e𝑢+e𝑡的距离与随机<u, i, t>物品e𝑖的嵌入与e𝑢+e𝑡的距离的差的ReLU。然后使用BPR一个端到端联合学习框架，将推荐任务和TransTag正则化结合起来，准确识别用户的实质性偏好。
* 本文探讨了制约现有基于特征的标签感知推荐发展的稀疏性、歧义性和冗余性等问题，并构建了CTG来缓解这些问题。

## 2021-05-15
### Spatial-Temporal Convolutional Graph Attention Networks forCitywide Traffic Flow Forecasting
#### Xiyue Zhang, Chao Huang, Yong Xu∗, Lianghao Xia

* 该论文提出了一种时空卷积图注意力网络来解决城市区域交通流量预测问题，主要针对现有工作中的以下两点不足：（1）缺乏全局区域之间的依赖；（2）未能考虑到不同频道的空间信息对流量预测的不同贡献程度；因此文中提出的Spatial-Temporal Convolutional Graph Attention Network (ST-CGA)可以有效挖掘多粒度的时间动态性和全局区域依赖。
* ST-CGA主要分为以下4个模块：
  * 跨区域交通依赖编码：对每个粒度的流量特征使用自注意力编码器和多头图注意力网络计算其隐特征表示
  * 区域空间关系建模：使用基于卷积的残差单元建模不同区域的空间关联，通过频道感知再校准网络增强表示能力
  * 跨粒度模式结合：使用门机制融合不同粒度的特征表示
  * 外部因素融合：将天气、气温、风速和假日特征与时空特征相连共同预测流量
* 本文模型不复杂是已有模型的堆积，但写作用了很多比较华丽的辞藻说明其特点和优势，在描述模型时给模型的每个部分都取了与任务相关的名称并说明了选用该模块的优势。实验评价部分的baseline非常完整且有体系，可以参考。

## 2021-06-06
### Game-Theoretic Cross Social Media Analytic: How Yelp Ratings Affect Deal Selection on Groupon?
#### Chih-Yu Wang , Member, IEEE, Yan Chen , Senior Member, IEEE, and K. J. Ray Liu, Fellow, IEEE

* 开发了一个博弈论的社会学习框架，用来自 Yelp 的外部信息对 Groupon 中的理性交易选择行为进行建模。
* 提出了一种基于中餐厅博弈的随机学习模型，以了解理性客户如何根据外部评论的知识选择交易以及对其他客户引起的外部性的关注。
* 进行了为期一年的社交媒体实验，以追踪 Groupon 上交易之间的竞争以及对 Yelp 记录中相应评级的影响。
* 基于学习模型和社交媒体数据集，我们在具有现实设置的交易网站上分析了提议的交易选择游戏。所提出的社会学习框架的性能通过模拟进行评估。
* 与基线策略相比，文章所提出的框架显着提高了社会福利和客户效用。文章还得出了顾客会以理性的方式做出决策，而不是遵循基线的策略，
* 但文章仍有提高决策准确性的空间，例如使用多个信息源GoogleMap或者Twitter上的评论。

## 2021-06-13
### Multiple Rumor Source Detection with Graph Convolutional Networks
#### Ming Dong, Bolong Zheng, Nguyen Quoc Viet Hung, Han Su, Guohui Li. CIKM, 2020

* 文章基于感染状态的分析，对谣言来源进行识别，提出了Graph Convolutional Networks based Source Identification (GCNSI)模型。
* 该模型有两大亮点：
  * 提出了一种输入生成算法来产生训练样本。
  * 基于两个假设：源显著性和谣言中心性，采用GCN层来捕获特征，修改了传统GCN层的输入和损失函数。
* 文章提出了两类传播模型：感染模型（SI、SIS、SIR）、影响模型（LT、IC)。
* 多谣言源检测(MRSD)的输入是给定网络的多个不同感染状态，输出是真实的谣言源。根据MRSD的性质，可以认为它是多标签分类问题的一个方差，目的是给G中的每个节点分配一个二值标签(0,1)。
* 模型GCNSI：首先由G生成拉普拉斯矩阵，然后由生成算法生成一组训练样本。然后，每个训练样本x流经多个GCN层和一个单一的稠密层。GCN层的激活函数为ReLU，致密层的激活函数为Sigmoid。最后，GCNSI的预测输出为y。

## 2021-06-19
### STP-UDGAT: Spatial-Temporal-Preference User DimensionalGraph Attention Network for Next POI Recommendation
#### Nicholas Lim, Bryan Hooi, See-Kiong Ng, Xueou Wang, Yong Liang Goh, Renrong Weng, Jagannadan Varadarajan. CIKM, 2020

* 文章提出了一种基于用户历史访问过的POI和LBSN中全局时空偏好信息的下一个POI推荐模型Spatial-Temporal-Preference User Dimensional Graph Attention  Network (STP-UDGAT)。
  * 模型处理图的基本算法模块为Dimensional GAT。
  * 模型构建了5种图：
    * 用户历史访问的兴趣点全连接图（local view）
    * 邻近兴趣点空间距离图 （global view）
    * 兴趣点访问时间顺序图 （global view）
    * 兴趣点相邻访问图 （global view）
    * 用户相似性图 （global view）
  * 实验在6个数据集上进行，包括交通工具轨迹数据集、恐怖袭击地点数据集、4个LBSN数据集，实验结果证明提出的模型在其中3个数据集上是最优的，其他3个数据集上模型的变体（只利用了一部分图）性能更好，作者对这种结果进行了解释。性能比较选用的baseline不全，不包括一些新的基于图的POI推荐算法。

## 2021-07-04
### LineChaser: A Smartphone-Based Navigation System for Blind People to Stand in Lines
### Masaki Kuribayashi Seita Kayukawa Hironobu Takagi  Chieko Asakawa Shigeo Morishima 

* 文章开发了一种用于盲人排队的基于智能手机的导航系统，帮助盲人在公共场所排队等候。 系统引导盲人到线路末端，然后帮助他们跟随线路移动。
* LineChaser 使用智能手机中的 RGB 摄像头来检测附近的行人，并使用内置的红外深度传感器来估计他们的位置。 通过行人位置估计，LineChaser 确定附近的行人是否排队，并使用音频和振动信号通知用户何时应该开始/停止向前移动。 通过这种方式，用户可以在保持社交距离的同时保持正确定位。
* 文章亮点在于解决了新冠疫情期间盲人的排队问题，疫情期间人与人需要保持更大的社交距离以及需要戴口罩，这会阻碍盲人从听觉感知区域找到目标，从而难以跟随目标。
* 文章设计了两种排队形式直线和蛇形，实验结果都表现很好，用户有91.7% 的准确率停在可接受的位置。
* 系统之后可以开发适应用户导航辅助技能（手杖或导盲犬）的用户界面，以及对盲人培训教会盲人用户使用这技术也是一个挑战，将软件推广可能会遇到困难。


## 2021-07-09
### A Survey on Knowledge Graph-Based Recommender Systems
### Qingyu Guo, Fuzhen Zhuang, Chuan Qin, Hengshu Zhu, Senior Member, IEEE, Xing Xie, Senior Member, IEEE, Hui Xiong, Fellow, IEEE, and Qing He. TKDE, 2020.

* 论文将基于知识图谱的推荐系统分成三大类：基于嵌入的方法、基于连接的方法、基于传播的方法
* 基于嵌入的方法:两阶段学习法、联合学习法、多任务学习法。基于嵌入的方法有两个基本模块，一个是图嵌入模块，用于学习KG中实体和关系的表示；另一个是推荐模块，用于估计用户ui对学习到的特征的项目vj的偏好。根据这两个模块在框架中的关联方式，将基于嵌入的方法分为:两阶段学习法、联合学习法、多任务学习法。
* 基于连接的方法:基于元结构的方法，基于路径嵌入的方法。基于连接的方法有两种主要的方法来探索KG中的连接信息。第一个方向是利用图中的元结构(包括元路径和元图)来计算实体间的相似度；基于相似度的元结构可以作为用户和项目表示的约束，也可以用于预测交互历史中相似用户或相似项目的用户兴趣。第二种解决方案是将用户-商品对或商品-商品对之间的连接模式编码为向量，将向量集成到推荐框架中。这种方法称为基于路径嵌入的方法。
* 基于传播的方法:细化用户表示，细化项目表示，细化用户和项目表示。为了充分利用KG中的信息，人们提出了基于传播的方法来集成实体和关系的表示，并结合高阶连接模式来实现更个性化的推荐。基于传播的方法基于嵌入传播的思想，其中常用的实现方法是基于GNN技术。这些方法通过聚合KG中多跳邻居的嵌入来细化实体表示。然后，利用丰富的用户界面表示和潜在的物品vj来预测用户的偏好。根据在消息传播过程中所细化的实体类型来细分这个类别。


## 2021-08-07
###  BERT4Rec: Sequential Recommendation with Bidirectional Encoder Representations from Transformer
###  Fei Sun, Jun Liu, Jian Wu, Changhua Pei, Xiao Lin, Wenwu Ou, and Peng Jiang Alibaba Group, Beijing, China
CIKM'19.

* 现有的推荐系统的方法——“使用从左到右的顺序模型将用户的历史交互行为编码为一个向量(即用户偏好的表征)，并基于这个隐藏的表征提出建议”，这种单向模型限制了历史序列中项目的隐藏表示的能力，其中每个项目只能编码前一个项目的信息。此外，另一个限制是以前的单向模型最初是针对具有自然顺序的序列数据，如文本和时间序列数据。它们通常假定数据的顺序是严格的，而在现实应用程序中，用户行为并不总是如此。由此作者提出自己的新模型BERT4Rec。
* 该模型使用Google的Bert模型作为基础，这样模型可以利用来自左右的上下文信息。然后这样做新的问题就又出现了，使用双边序列推荐可能会造成信息泄露，于是模型又使用了Cloze task，对部分item进行遮盖，将序列最后的预测目标放在最后。使用cloze task不仅解决了信息泄露的问题，同时还可以生成更多的样本。
* 该论文在实验部分对比了多个先进的模型，证明了模型的优越性。同时消融实验也验证了模型各个部分都发挥了作用。

## 2021-8-15
### You Are Who You Know: Inferring User Proﬁles in Online Social Networks
### Alan Mislove, Bimal Viswanath, Krishna P. Gummadi, Peter Druschel. Proc. of ACM WSDM, 2010.
论文研究了一个问题：给定在线社交网络中部分用户的属性，能否推断出剩余用户的属性？
数据集包含两部分：
* 莱斯大学本科生和研究生Facebook数据集
* 新奥尔良地区Facebook网络

  然后文章研究了网络属性亲和力

* 文章发现有共同属性的用户更可能成为朋友
* 文章提出了：使用归一化电导度量 C 检测单个社区的算法。文章根据用户属性将网络划分为社区，然后使用模块化量化所得社区的强度。
* 文章提出一种推断用户属性的方法。通过检测网络中的社区来推断用户属性。
* 文章发现当只有 20% 的用户具有已知属性，其余用户的属性可以以超过 80% 的准确率进行推断。


## 2021-09-05
### Global Context Enhanced Graph Neural Networks for Session-based Recommendation. 
### Ziyang Wang, Wei Wei, Gao Cong, Xiao-Li Li, Xian-Ling Mao, Minghui Qiu. SIGIR, 2020.

* 基于会话的推荐系统主要分为两类：基于相似性、基于链。然而这两种方法都存在缺陷，在基于会话的推荐系统中引入深度学习是一种很好的解决方法。
* 作者提出了一种新型的推荐系统：全局上下文增强图神经网络（Global Context Enhanced Graph Neural Networks），也就是GCE-GCN。
* 作者提出从会话图和全局图中分别学习两级商品嵌入:(i)会话图，会话图是通过对当前会话中的两两项转换建模来学习会话级商品嵌入;(ii)全局图，它是通过对会话(包括当前会话)上的两两项转换建模来学习全局级别的商品嵌入。
* 在GCE-GNN中，作者提出了一种新的全局级的商品表征学习层，该层采用会话感知的注意机制，递归地合并全局图中每个节点的邻居嵌入。
* 作者还设计了一个会话级的商品表征学习层，该层在会话图上使用GNN来学习当前会话中的会话级商品嵌入。
* GCE-GNN通过注意机制将学习到的商品表征在两个层次上进行聚合。作者还提出了一个位置感知的注意，在商品嵌入中加入了反向位置信息，这表明了基于会话的推荐的优越性。


## 2021-10-04
### Dynamic Heterogeneous Graph Neural Network for Real-time Event Prediction.
### Wenjuan Luo, Han Zhang, Xiaodi Yang, Lin Bo, Xiaoqing Yang, Zang Li, Xiaohu Qie, Jieping Ye. KDD, 2020.

* 提出一个工作流，为每个需要预测的实时事件构建一个以事件为中心的异构图。
* 提出一种基于注意的GNN模型，为每个事件嵌入动态生成的图。
* 实验表明，递归神经网络可以进一步捕捉到事件之间更多的时间依赖性。
* 通过将该框架应用于滴滴平台上的两个实际应用，表明该框架可广泛应用于各种实时事件预测问题。
* 本文通过构造动态异构图，提出了一种新的实时事件嵌入框架。框架以归纳的方式学习新事件的嵌入，它从由不同类型的事件组成的具有综合关系的异构图中聚合邻居信息。通过在不同级别上精心设计的GATs，捕获事件之间的语义和结构信息。


## 2021-10-18
### Fraud Transactions Detection via Behavior Tree with Local Intention Calibration.
### Can Liu, Qiwei Zhong, Xiang Ao, Li Sun, Wangli Lin, Jinghua Feng, Qing He, Jiayu Tang. KDD, 2020.

* 这是欺诈交易检测任务中的第一个尝试，使用树拓扑重新组织用户顺序行为，以更好地建模用户意图。作者提出根据网页层次结构所限制的跳转关系来完成重组。
* 作者提出一种新的基于树的神经模型LIC Tree-LSTM来解决问题。模型配备了跨分支的注意机制，以捕获不同用户意图的重要性。同时，作者设计了一种校正方法，通过弱化无关行为来进一步平衡局部意图和全局意图。
* 在阿里巴巴平台的真实数据集上的实验证明了LIC Tree-LSTM在线下和在线评估中的有效性。此外，该模型具有良好的可解释性。

