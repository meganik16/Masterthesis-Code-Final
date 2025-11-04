# Master Thesis Code Repository

This repository contains the code and implementation for the QLoRA fine-tuning pipeline developed in the thesis "Adaptation and Evaluation of Lightweight LLMs for
Structured Output in Ticket Systems". 

The trained models can be found on HuggingFace. 

## Code files 
- Divided into 4 main sections/folders
  1. Code_Data: For the data adaptation notebook
  2. Code_Frontend: For the streamlit frontend
  3. Code_Model_Evaluation: For the two main evaluation pipelines and the evaluation data in CSV, additionaly the first test benchmark with models searched on HF 
  4. Code_Model_Train: The Sweep and Training notebook 


## Data
- Data and results are stored in appropriate subdirectories in "data":
  1. Final Subset: The final 80/20 split for Training and Evaluation and the 3 train/val 85/15 splits for the different models
  2. Intermediate_Subset: Some in-between files when adaptations were done
  3. Raw: The raw files downloaded from HuggingFace are not in the repo due to the file size


## Requirements
- Python 3.12
- Additional dependencies can be installed via requirements.txt
- Please note that some notebooks were executed on Google Colab (Training, Sweeping, Inference)

## Usage
Refer to the individual Python notebook files for specific implementation details/comments

The Frontend can be executed by opening a new terminal and using the "streamlit run Code_Frontend/Frontend.py" command. A new browser window will open. 
Then the model needs to be downloaded manually in the Frontend which can take some time, for Gemma a HF token is needed. 

The evaluation in terms of structural evaluation and inference and the training sweeps and runs were done on Google Colab and the notebooks downloaded. 
Please use sufficient computing for usage (L4 for training and A100 for inference). 

Please be advised that the data notebook can be seen more as a step by step adaptation, not a run-trough pipeline. 

Additionally the .bib file from the Latex thesis / from the Zotero libary is included for detailed information about the bibliography. 

## Contact
For any questions please contact: nschenk@mail.upb.de