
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

(From terminal) 

    Go to your home directory:

    cd ~

    type this command:

    sudo gedit ~/.bashrc

this will ask you for root password, as you want to set the path.

    make a variable HOME = /home/user/data -> as your home to access the information. and use this variable like:

    PATH = ${HOME}/path_to_the_desired_application

before exiting the bashrc file, save the modified changes... This should work and you can edit your path in bashrc file.








