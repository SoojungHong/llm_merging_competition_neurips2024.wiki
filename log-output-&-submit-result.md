### interpretation of following

(example) 

`tar -cvf {merging_method}.tar LLM-Merging`

(instruction) 

`tar -cvf tarName.tar /path/to/directory`

--> tar (compress) following directory in the path, to tar file as new_merging_method.tar

### how many models 


       ` self.list_models = [("lorahub/flan_t5_xl-wiki_qa_Is_This_True_", "30a1ee2f857196c1eb996d854548cc19f45ac642"),`
                            `("lorahub/flan_t5_xl-kilt_tasks_hotpotqa_complex_question", "27d014366bec1c5333ba2e2fae966b7de3c02df1"),`
                            `("lorahub/flan_t5_large-super_glue_wic", "8f3252a3e914170e116c46b2353eaa3225eb33f1")]`

result in /output/flan_t5_avg/scores.jsonl

`{"cosmos_qa": {"accuracy": 0.736}, "xsum": {"rouge1": 0.37, "rouge2": 0.175, "rougeL": 0.318, "rougeLsum": 0.319}}`


### How to archive for submission 

The name of the tar file should be the merge method stated in the setup.py 

(llm-merging) soojung@soojung-X299-UD4:~/LLM-Merging$ tar -cvf new_flan_t5_avg.tar ~/LLM-Merging






