# **Title**

**Do Discrete Speech Tokens Carry Meaning?
Evaluating Semantic Stability and Reasoning over Speech Representations**

## **Keywords**

Discrete Speech Tokens; Speech Language Models; Semantic Stability; Spoken Question Answering; Spoken Dialogue; Multimodal Reasoning; Self-Supervised Speech Representation

## **TL;DR**

We investigate whether discrete speech tokens encode semantic information beyond acoustic compression.
By quantifying semantic stability and evaluating spoken QA and dialogue reasoning, we show that semantically stable tokens enable stronger reasoning, independent of reconstruction quality.

## **Abstract**

Recent advances in speech language models and real-time voice agents increasingly rely on discrete speech tokens as intermediate representations between audio and language models. While such tokens have demonstrated strong empirical performance, it remains unclear whether they function merely as acoustic compression units or genuinely encode semantic information that supports reasoning.

In this work, we study whether discrete speech tokens can *carry meaning*. We introduce the notion of **semantic stability**, measuring the invariance of token sequences under acoustic variations such as speaker identity, speaking rate, and prosody while preserving semantic content. We systematically evaluate widely used speech tokenizers, including HuBERT-based units, w2v-BERT representations, and neural audio codecs, under a unified downstream framework.

Through spoken question answering, dialogue understanding, and minimal-pair reasoning tasks, we demonstrate a strong correlation between semantic stability and reasoning performance. Crucially, we show that higher reconstruction fidelity does not necessarily lead to better reasoning, whereas semantically stable tokens consistently improve inference accuracy. Additional ablation experiments, including token shuffling and masking, provide causal evidence that reasoning performance depends on structured semantic information encoded in token sequences.

Our findings suggest that discrete speech tokens can act as linguistic symbols rather than mere acoustic surrogates. This work provides a principled evaluation framework for speech tokens and offers insights into the design of future speech language models and unified multimodal token representations.
