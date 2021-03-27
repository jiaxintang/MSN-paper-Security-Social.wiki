# 2021-3-27
## Event Detection on Microposts: a Comparison of Four Approaches
## ### Akansha Bhardwaj, Albert Blarer, Philippe Cudr´e-Mauroux, Vincent Lenders, Boris Motik, Axel Tanner, and Alberto Tonon

## * 由于推特数据数量多，种类复杂，碎片化，并且未注册的用户也可以进行浏览。论文对基于推特的微博数据进行事件监测，并对比了四种方法。最后用精度和相对召回率进行评估。
## * 基线方法：PSQ，第二种查询扩展方法TQE，文章重新定义了Metzler et al的算法。
## * Embedding方法：为了能让模型在推特数据上有更好的表现，文章提出了新的Word2Vec模型进行查询扩展。
## * 文章提出Arma Tweet方法：分为语义分析和事件检测阶段
##   语义分析阶段：
##   首先将三元组转换为四边形（链接DBpedia和WordNet知识库）
##    其次再进一步将四边形转换为知识图
## * 论文之后的工作：将关键字法和Arma Tweet方法相结合能提高召回率，且不降低精度。
