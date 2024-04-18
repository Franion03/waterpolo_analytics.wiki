# Waterpolo analytic System
The main pourpose of this project is to create a video analysis tools specific for waterpolo pourposes. the idea is based in this research: https://github.com/jackwu502/NSVA/tree/main
and also in this video:
https://www.youtube.com/watch?v=L23oIHZE14w&t=4438s&ab_channel=CodeInaJiffy

This project should consist on the following parts:
- player tracker
- ball tracker
- court mapper
- Actions recognition
- Goal (Score)
- Shot Detection
- pose estimator
- Start of Game (SoG)
- Player Detection and Color Classification
Also we  have to deploy the hole project in the best way, in order to do that we are going to use the TFX tools, and also the Tensorflow pipeline and ternsorflow serving.

Another idea can be found in this website:
https://dev.to/stephan007/open-source-sports-video-analysis-using-maching-learning-2ag4 

## Architecture
Following the best ML Ops practises we will need to use a proper behaviour in order to do that we will follow the next standard:
https://ml-ops.org/content/mlops-principles

![image](https://github.com/Franion03/waterpolo_analytics/assets/64858535/2f84fa2d-caf0-472c-947d-6b4872b9915b)

https://www.tensorflow.org/tfx
https://blogs.nvidia.com/wp-content/uploads/2020/09/MLOps-Neal-Analytics.png
https://blogs.nvidia.com/blog/what-is-mlops/

## Data
the dataset can be fetch from: 
https://images.cv/dataset/water-polo-image-classification-dataset
https://universe.roboflow.com/chris-kreienkamp/water-polo

### Data classification and annotation
An overview of the annotation process will be resumed here

## Pipeline
For each model we will need to build a pipeline to be shown while pushing the code in order to have a working solution so show
https://www.tensorflow.org/tfx/guide/understanding_tfx_pipelines



## Ensemble Learning
here we are going to try to ensamble all the models
https://aryanbajaj13.medium.com/ensemble-models-how-to-make-better-predictions-by-combining-multiple-models-with-python-codes-6ac54403414e



## Data crunching

## Deployed architecture
We will also need to deploy in a correct way all the models and probably integrate them in a proper cloud solution wrapping all the parts in their own kubernetes cluster.
