
## Sequential Deep Learning Recommendation Model (DLRMv3) Implementation

Sequential models represent the latest evolution in recommendation systems, also known as generative recommenders (GR). In 2024, the Hierarchical Sequential Transduction Unit (HSTU) [paper](https://arxiv.org/pdf/2402.17152) demonstrated that these models can outperform traditional "Embedding & MLP"-based models (such as DLRMv1, DCNv2, Wide & Deep) and other GRs like SASRec. More recently, in February 2026, DLRMv3 was [released](https://mlcommons.org/2026/02/dlrmv3-inference-meta/) along with its [official source code](https://github.com/mlcommons/inference/tree/master/recommendation/dlrm_v3). DLRMv3 incorporates HSTU blocks and simplifies the original HSTU architecture. The HSTU paper also established that scaling laws apply to recommendation systems, enabling these architectures to be pre-trained and used as foundation models for general recommendation tasks. This is a significant advancement that deserves more attention. To deepen my understanding, I decided to implement DLRMv3 from scratch.

#### References
1. [Actions Speak Louder than Words](https://arxiv.org/pdf/2402.17152)
2. [DLRMv3: Generative recommendation benchmark in MLPerf Inference](https://mlcommons.org/2026/02/dlrmv3-inference-meta/)
3. [DLRMv3 official Implementation](https://github.com/mlcommons/inference/tree/master/recommendation/dlrm_v3)