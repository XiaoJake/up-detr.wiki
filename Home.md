https://mp.weixin.qq.com/s?__biz=MzIwMTE1NjQxMQ==&mid=2247582739&idx=2&sn=c16357499576a037ff701fb856d1aa2a&chksm=96f1f647a1867f5124fbe93346cf5be4099850b27b623ca875dceeb53369cd61fcb8f0edc63e&mpshare=1&scene=1&srcid=1011Uix4odbjlyrCPa8Gq1hn&sharer_sharetime=1633930708004&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=3.1.18.6007&platform=win#rd

基于Transformer编码器-解码器结构的DETR达到了与Faster R-CNN类似的性能。受预训练Transformer在自然语言处理方面取得巨大成功的启发，作者提出了一种基于random query patch detection 预训练代理任务的无监督预训练DETR（UP-DETR）来用于目标检测。

该模型在预训练过程中，能够从原始图像中检测出查询patch。在预训练任务中，作者主要解决了两个关键问题:多任务学习 和多查询定位 ：
1)为了权衡代理任务中的分类和定位的重要性，作者冻结了CNN主干网络，并提出了一个与patch检测联合优化的patch特征重构分支 。
2)为了实现多查询定位，作者基于单查询patch，将其扩展到具有对象查询shuffle 和注意力掩码 的多查询patch中，进一步缩小预训练任务和目标检测任务之间的gap。

实验表明，UP-DETR显著提高了DETR的性能，在目标检测、one-shot检测和全景分割任务上具有更快的收敛速度和更高的精度。
