### 1 Table & Image list:
UMAP results using prompts from KE and FT. \
Combine prompts = mixing KE prompts and FT prompts\
Seperated prompts = one sub-image for FT prompts and one sub-image for KE prompts.

#### Tables of activation shift analysis
Layer-wise drift results breakdown: [act_res_breakdown1.pdf](./act_res_breakdown1.pdf)\
Directional similarity result breakdown: [act_res_breakdown2.pdf](./act_res_breakdown2.pdf)

#### Images of UMAP
UMAP results of combined prompts of GPT2-XL: [umap_rest_cases_gpt2xl.pdf](./umap_rest_cases_gpt2xl.pdf)\
UMAP results of combined prompts of GPT-J: [umap_rest_cases_gptj.pdf](./umap_rest_cases_gptj.pdf)\
UMAP results of combined prompts of Llama2-7b: [umap_rest_cases_llama2.pdf](./umap_rest_cases_llama2.pdf)\
UMAP results of seperated prompts of GPT2-XL: [act_umap_single_source_gpt2.pdf](./act_umap_single_source_gpt2.pdf)\
UMAP results of seperated prompts of Llama2-7b: [act_umap_single_source_llama2.pdf](./act_umap_single_source_llama2.pdf)


### 3 Breakdown of activation shift analysis
The statistical results of layer-wise drift and directional similarity analysis are presented in 
[Tab.1]((./act_res_breakdown1.pdf)) and [Tab.2](./act_res_breakdown2.pdf), respectively.


### 2 UMAP related analysis
To assess the effect of FT on the edited models, we select **six** samples following the edited layers at fixed intervals, 
which are determined by model’s total number of layers. For example, GPT2‑XL has 28 layers, with layers 13 through 17 edited, 
and we sample from layer 17 and use 6 as the interval. In detail, sampling interval for GPT2-XL, GPT-J, and Llama2 are 
6, 4, and 4, respectively. Visualizations of additional layers from GPT2‑XL, GPT‑J, and Llama2 are presented in 
[Fig.1](./umap_rest_cases_gptj.pdf), [Fig.2]((./umap_rest_cases_gptj.pdf)), and [Fig.3](./umap_rest_cases_llama2.pdf), 
respectively.
