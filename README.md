<div align=center> 

# ReSQue 🚨: Representative Surrogate Query for<br>Streaming Video KV Cache Compression

[Daehyeon Choi](https://choidaedae.github.io) $^1$, [Sangwoo Youn](https://sang-w00.github.io) $^1$, [Chanho Park](https://charlieppark.kr) $^1$, [Jaihoon Kim](https://jh27kim.github.io/) $^1$,

[Phillip Y. Lee](https://phillipinseoul.github.io) $^1$, [Byung-Kwan Lee](https://byungkwanlee.github.io/ByungKwanLee-CV/) $^2$, [Minhyuk Sung](https://mhsung.github.io/) $^1$

**$^1$ KAIST**   **$^2$ NVIDIA**

<p>
<a href='https://resque-streaming-kv.github.io/ReSQue.pdf'><img src='https://img.shields.io/static/v1?&logo=adobeacrobatreader&label=Paper&message=PDF&color=B31B1B'></a>
<a href='https://resque-streaming-kv.github.io/'><img src='https://img.shields.io/badge/Project-Page-blue'></a>
</p>

</div>

<p align="center">
  <img src="assets/teaser.png" width="95%" alt="ReSQue overview" />
</p>

## Abstract

Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information. We introduce **ReSQue** (**Representative Surrogate Query**), which directly learns reusable queries to preserve information needed by future questions. We define *oracle attention* as the attention averaged over possible future questions, whose highest-scoring tokens maximize expected attention retention for a fixed cache. Since this oracle is unavailable, ReSQue constructs *target attention* by averaging question attention for each calibration video and directly optimizes head-level query vectors to match its distribution. Once learned, these queries are reused across videos and compression rounds, scoring cached keys without additional model or scorer-network forward passes. We evaluate ReSQue on three MLLM backbones and four video QA benchmarks. ReSQue achieves the best or tied-best accuracy in 25 of 27 long-video settings. Further analyses demonstrate closer alignment with future-question attention and efficient streaming compression with low recurring computational overhead.

## Code

Coming soon.
