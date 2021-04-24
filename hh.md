# Understanding WeChat User Preferences and “Wow” Diffusion
Fanjin Zhang, Jie Tang*, Fellow, IEEE, Xueyi Liu, Zhenyu Hou, Yuxiao Dong, Jing Zhang, Xiao Liu, Ruobing Xie, Kai Zhuang, Xu Zhang, Leyu Lin, and Philip S. Yu, Fellow, IEEE
* 本文提出了一种统一模型DiffuseGNN来预测用户在微信热门故事功能中的Wow和Click行为
* 并且对基于GNN的信息扩散模型进行了优化，提出基于GAT和点注意的GNN模型，考虑到了节点之间的交互
* 论文还考虑了二阶特征交互，适应于微信本地化社交的场景，通过图形过滤器进行特征平滑
* 本文的预测结果和另外的9种分类模型相比，效果有显著提升。并且还将模型运用至微博数据，来测试模型的泛化能力
