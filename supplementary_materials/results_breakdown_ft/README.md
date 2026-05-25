### 1 Table list:
DS perf (%) = Downstream task performances in percentage\
CF = COUNTERFACT dataset\
All models are edited-then-fine-tuned (M_ed_ft)

Average scores (%) over downstream tasks for groups of all FT method: [overall_dstask_perf.pdf](./overall_dstask_perf.pdf)\
Average decrease ratio (%) caused by KE: [ft_perf_ke_wise.pdf](./ft_perf_ke_wise.pdf)

#### 1.1 Results breakdown of GPT2-XL
DS perf (%) of GPT2-XL being zsRE-edited and then not fine-tuned or full fine-tuned: 
[ds_breakdown_gpt2_zsre_ftgroup1.pdf](./ds_breakdown_gpt2_zsre_ftgroup1.pdf)\
DS perf (%) of GPT2-XL being zsRE-edited and then not LoRA or DoRA fine-tuned: 
[ds_breakdown_gpt2_zsre_ftgroup2.pdf](./ds_breakdown_gpt2_zsre_ftgroup2.pdf)\
DS perf (%) of GPT2-XL being CF-edited and then not fine-tuned or full fine-tuned:
[ds_breakdown_gpt2_cf_ftgroup1.pdf](./ds_breakdown_gpt2_cf_ftgroup1.pdf)\
DS perf (%) of GPT2-XL being CF-edited and then LoRA or DoRA fine-tuned: 
[ds_breakdown_gpt2_cf_ftgroup2.pdf](./ds_breakdown_gpt2_cf_ftgroup2.pdf)

#### 1.2 Results breakdown of Llama2-7b
DS perf (%) of Llama2-7b being zsRE-edited and then not fine-tuned or full fine-tuned: 
[ds_breakdown_llama2_zsre_ftgroup1.pdf](./ds_breakdown_llama2_zsre_ftgroup1.pdf)\
DS perf (%) of Llama2-7b being zsRE-edited and then not LoRA or DoRA fine-tuned: 
[ds_breakdown_llama2_zsre_ftgroup2.pdf](./ds_breakdown_llama2_zsre_ftgroup2.pdf)\
DS perf (%) of Llama2-7b being CF-edited and then not fine-tuned or full fine-tuned: 
[ds_breakdown_llama2_cf_ftgroup1.pdf](./ds_breakdown_llama2_cf_ftgroup1.pdf)\
DS perf (%) of Llama2-7b being CF-edited and then LoRA or DoRA fine-tuned: 
[ds_breakdown_llama2_cf_ftgroup2.pdf](./ds_breakdown_llama2_cf_ftgroup2.pdf)

#### 1.3 Results breakdown of Llama3.1-8b
DS perf (%) of GPT-J being zsRE-edited and then LoRA or DoRA fine-tuned: 
[ds_breakdown_llama3_zsre_ftgroup2.pdf](./ds_breakdown_llama3_zsre_ftgroup2.pdf)\
DS perf (%) of GPT-J being zsRE-edited and then LoRA or DoRA fine-tuned: 
[ds_breakdown_llama3_cf_ftgroup2.pdf](./ds_breakdown_llama3_cf_ftgroup2.pdf)

#### 1.4 Results breakdown of GPT-J
DS perf (%) of GPT-J being zsRE-edited and then not fine-tuned or full fine-tuned: 
[ds_breakdown_gptj_zsre_ftgroup1.pdf](./ds_breakdown_gptj_zsre_ftgroup1.pdf)\
DS perf (%) of GPT-J being zsRE-edited and then LoRA or DoRA fine-tuned: 
[ds_breakdown_gptj_zsre_ftgroup2.pdf](./ds_breakdown_gptj_zsre_ftgroup2.pdf)\
DS perf (%) of GPT-J being CF-edited and then not fine-tuned or full fine-tuned: 
[ds_breakdown_gptj_cf_ftgroup1.pdf](./ds_breakdown_gptj_cf_ftgroup1.pdf)\
DS perf (%) of GPT-J being CF-edited and then LoRA or DoRA fine-tuned: 
[ds_breakdown_gptj_cf_ftgroup2.pdf](./ds_breakdown_gptj_cf_ftgroup2.pdf)


### 2 Extended discussion
Illustrated in [Tab.1](./overall_dstask_perf.pdf), most M_ed_ft exhibit performance degradation on downstream 
tasks compared to their counterparts M_ft, cross KE methods, and editing datasets. Of the 144 fine-tuned cases, 122 cases 
experience decline, while the remaining cases exhibit an increase in downstream performance. The largest decline occurs 
when Llama2 is edited with AlphaEdit on 100 counterfactual facts, followed by LoRA fine-tuning, resulting in a drop of 
43.76 p.p. in accuracy rate (from 79.87% to 36.11%). Among the three fine-tuning methods, DoRA is the most severely 
affected by KE, as indicated by the predominance of green cells, whereas full fine-tuning is the most robust, with 11 
out of 36 configurations showing even improved performance. A detailed analysis of downstream task performance across 
experiment settings is provided in [Tab.2](./ft_perf_ke_wise.pdf).

#### FT method wise
Show in [Tab.1](./overall_dstask_perf.pdf), LoRA exhibits the smallest average performance decrease (-6.02%) compared to DoRA (-6.88%) and Full fine-tune (-14.69%). 
In terms of stability, DoRA demonstrates the lowest standard deviation ($7.5$) across models, indicating that the impact 
of KE on DoRA remains relatively consistent regardless of the base model. Notably, models without fine-tuning behave more 
erratically: the "No ft" group shows the highest average magnitude of change (Avg_m = 49.46%) and standard deviation 
(Std_m = 169.81), suggesting high variability. This instability may be attributed to base models' relatively poor 
performances on downstream tasks.

#### Model wise
We found that **GPT2-XL demonstrates the most stable performance across different KE methods and datasets among models evaluated**. 
As shown in [Fig.1](./ft_perf_ke_wise.pdf), GPT2-XL has the smallest varying range from -0.67% to 2.36%. In contrast, 
other models exhibit more variability. For instance, Llama2 experiences a significant fluctuation, with performance ranging 
from 9.96% to 4.62%.

#### KE task wise
**MEMIT generally leads to a smaller reduction in fine-tuning performance compared to AlphaEdit**. As illustrated in 
[Fig.1](./ft_perf_ke_wise.pdf), AlphaEdit has the largest average decrements of 9.96% which appears on Llama2. A similar 
pattern is also observed for GPT-J, where AlphaEdit show larger decrements (6.68% vs 2.52%, and 4.57% vs 2.8%) across both 
datasets.

**COUNTERFACT dataset tends to cause more severe drops in fine-tuning performance**, as evidenced by the top two largest 
performance declines in [Fig.1](./ft_perf_ke_wise.pdf) (9.96%, 7.92%) occurring in cases involving COUNTERFACT as KE dataset. 

**Number of edits also introduces a high degree of variability**, with different patterns observed across models, as detailed 
in [Tab.1](./overall_dstask_perf.pdf). For example, GPT-J edited with zsRE using MEMIT shows an improvement in FT performance 
from 36.95% to 40.92% as the number of edits increases from 100 to 1000, followed by a slight decline to 39.69% when the 
number of edits reaches 10,000. Conversely, GPT-J, edited with zsRE and fine-tuned with the full dataset, shows a reverse 
trend, with performance dropping from 35.75% to 33.46% and then rising back to 35.5% as the editing number increases. 
In addition to these curve-like patterns, a common trend observed in some models is a monotonic decrease in performance. 
For example, in the case of Llama2 edited by AlphaEdit and fine-tuned by DoRA, the performance consistently drops as the 
number of edits increases, where performance falls from 78.95% (10^2 edits) to $69.61\%$ (10^3 edits), and eventually to 
63.62% (10^4 edits).