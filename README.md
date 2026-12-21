# CraDG
This is the official codebase for **Cross-Attention Guided Drug-Gene Interaction(CraDG) Modeling for Cancer Drug Response Prediction and Target Inference**.




![Model Architecture](figures/pipeline.png)

a. Technology pipeline and general model architecture. 

b. Learning strategy of incorporating prior knowledge on drug-gene interaction. 

c. Detailed illustration of the self-attention GraphFormer architecture for processing drug chemical structure input. 

d. Detailed illustration for Drug-Gene cross-attention architecture design for important gene ranking and selection.

## Installation

CraDG works with Python >= 3.11.9 Please make sure you have the correct version of Python, and with anaconda and Geneformer installed

```bash
conda create -n "envtest" python=3.11.9
conda activate envtest
bash requirement.txt
```

## Tutorial
The tutorial for running MIDI is listed step-by-step in [CraDG_tutorial.ipynb](CraDG_tutorial.ipynb)

Our pre-trained model parameters are stored [here](Pre_train_model) 


## Acknowledgements
