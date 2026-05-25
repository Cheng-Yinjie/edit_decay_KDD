### 1 Table list
FT performance (%) of **Llama2-7b** being edited using AlphaEdit on CF, and then DoRA
fine-tuned with specific layers: [llama2_ft_selected_layers_ds.pdf](./llama2_ft_selected_layers_ds.pdf)\
FT performance (%) of **GPT-J** being edited using AlphaEdit on CF, and then DoRA
fine-tuned with specific layers: [gptj_ft_selected_layers_ds.pdf](./gptj_ft_selected_layers_ds.pdf)\
KE performance (%) of **GPT-J** being edited and then DoRA fine-tuned with specific layers: 
[gptj_ft_selected_layers_ke.pdf](./gptj_ft_selected_layers_ke.pdf)\


### Experiment setups
CF = COUNTERFACT dataset;\
M_ed_ft_non-edited = fine-tuning only the layers that are not edited;\
M_ed_ft_edited = fine-tuning only the layers that are edited;\
M_ed_ft_all =fine-tuning all layers;

Specifically, we edit layer **3-8** for GPT-J and layers **4-8** for Llama2. Adapting fewer layers leads to larger weight 
updates within each layer, causing more substantial disruption to the stored edits. This explains why `M_ed_ft_edited` and 
`M_ed_ft_non-edited` erases more edits compared to `M_ed_ft_all`. Moreover, because the edited layers identified by 
Causal Tracing are influential for KE, fine-tuning only these layers is intuitively more effective for edit removal 
(explains why `M_ed_ft_edited` is better than `M_ed_ft_non-edited` in edit removing).

For **Llama2-7b**:\
[Tab.1](./llama2_ft_selected_layers_ds.pdf) shows the detailed downstream performance breakdown. We notice that, for 
task-specific performance aspect, fine-tuning only the edited layers may substantially degrade critical capabilities 
(e.g., HellaSwag).

For **GPT-J**, we choose cases as: \
(1) GPT-J being edited 100 facts from CF by MEMIT and then fine-tuned by DoRA;\
(2) GPT-J being edited 100 facts from zsRE by MEMIT and then fine-tuned by DoRA. \
The result for KE performance is shown in [Tab.2](./gptj_ft_selected_layers_ke.pdf) and the result for downstream 
performance is shown in [Tab.3](./gptj_ft_selected_layers_ds.pdf).