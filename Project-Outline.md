## Week 1
- [x] Create a git repository 

- [x] Make sure that all team members have write access to the github repository 

- [ ] Create a dedicated environment for you project to keep track of your packages 
    -> add the conda exported file to github @maya

- [x] Create the initial file structure using cookiecutter 

- [x] Fill out the make_dataset.py file such that it downloads whatever data you need and 

- [x] Add a model file and a training script and get that running 

- [x] Remember to fill out the requirements.txt file with whatever dependencies that you are using 

    - double check in the end everything is in there @maya, @jan

- [x] Remember to comply with good coding practices (pep8) while doing the project 

- [ ] Do a bit of code typing and remember to document essential parts of your code 

    - typing, docstrings? @maya

- [x] Setup version control for your data or part of your data 

    - was there in dvc, now data versioning in gcs 

- [x] Construct one or multiple docker files for your code 

- [x] Build the docker files locally and make sure they work as intended 

- [x] Write one or multiple configurations files for your experiments 

    - [ ] potentially more when tuning model 

- [x] Used Hydra to load the configurations and manage your hyperparameters 

***


## Model Monitoring: SOME solution 

- [ ] When you have something that works somewhat, remember at some point to to some profiling and see if you can optimize your code 

    - profiling & optimization once model is optimized? 

- [ ] Use Weights & Biases to log training progress and other important metrics/artifacts in your code. Additionally, consider running a hyperparameter optimization sweep. 

    - once model is optimized? 

***

- [x] Use Pytorch-lightning (if applicable) to reduce the amount of boilerplate in your code 

## Week 2

- [x] Write unit tests related to the data part of your code 

- [x] Write unit tests related to model construction and or model training 

- [x] Calculate the coverage. = 91% :) 

- [x] Get some continuous integration running on the github repository 

- [x] Create a data storage in GCP Bucket for you data and preferable link this with your data version control setup 

    - link this with your data version control setup: not useful in our case (ML) 

- [x] Create a trigger workflow for automatically building your docker images 

    - trigger - pr, push on main 

- [x] Get your model training in GCP using either the Engine or Vertex AI 

    - should work, currently everything in engine 

- [ ] Create a FastAPI application that can do inference using your model 

- [ ] If applicable, consider  the model locally using torchserve 

    - not useful 

- [ ] Deploy your model in GCP using either Functions or Run as the backend 

    - check whether useful, because model needs to loaded every time 

    - have everything in engine? Or use maybe vertex

## Week 3

- [ ] Check how robust your model is towards data drifting 

    - part of fridays video, deploy db?? 

- [ ] Setup monitoring for the system telemetry of your deployed model 

    - part of fridays video 

- [ ] Setup monitoring for the performance of your deployed model 
    - part of fridays video 

- [ ] If applicable, play around with distributed data loading 

- [ ] If applicable, play around with distributed model training 

- [ ] Play around with quantization, compilation and pruning for you trained models to increase inference speed 

***

##   Addtional 

- [ ] Revisit your initial project description. Did the project turn out as you wanted? 

- [ ] Make sure all group members have a understanding about all parts of the project 

- [ ] Uploaded all your code to github 