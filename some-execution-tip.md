
### If you do ` export PYTHONPATH=`pwd`  `

(llm-merging) soojung@soojung-X299-UD4:~/PycharmProjects/llm_merging_competition_neurips2024$ export PYTHONPATH=`pwd`

(llm-merging) soojung@soojung-X299-UD4:~/PycharmProjects/llm_merging_competition_neurips2024$ echo $PYTHONPATH

/home/soojung/PycharmProjects/llm_merging_competition_neurips2024


### How to execute following test command 

python llm_merging/main.py -m {merging_method}

python llm_merging/main.py -m llama_avg

or 

python llm_merging/main.py -m flan_t5_avg

`llama_avg` or `flan_t5_avg` are specified in setup.py-s entry point 


### Hugging Face Authentication Token 

name : cyrius11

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


(llm-merging) soojung@soojung-X299-UD4:~/PycharmProjects/llm_merging_competition_neurips2024$ export HF_AUTH_TOKEN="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"

### How to fix HF_AUTH_TOKEN setting error, during debugging, it failed to read HF_AUTH_TOKEN 

The temporary fix is setting following code, where os.environ["HF_AUTH_TOKEN"] is needed. 

os.environ["HF_AUTH_TOKEN"] = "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"

### how to set os.environ in linux

export HF_AUTH_TOKEN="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"






