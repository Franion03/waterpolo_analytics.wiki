# Waterpolo analytic System
The main purpose of this project is to create a video analysis tool specifically for water polo purposes: https://github.com/jackwu502/NSVA/tree/main and also in this video:

https://www.youtube.com/watch?v=L23oIHZE14w&t=4438s&ab_channel=CodeInaJiffy

This project should consist of the following parts
- Player Tracker
- ball tracker
- Field Mapper
- Action recognition
- Goal (Score)
- Shot detection
- Pose estimator
- Start of Game (SoG)
- Player detection and colour classification
We also need to make the best use of the hole project, so we will be using the TFX tools, as well as the tensorflow pipeline and tensorflow serving.

A different idea can be found on this web site: https://dev.to/stephan007/open-source-sports-video-analysis-using-maching-learning-2ag4 

## Architecture
According to the best practices of ML Ops, we need to use a proper behaviour and in order to do this, we are going to follow the next standard: https://ml-ops.org/content/mlops-principles

![image](https://github.com/Franion03/waterpolo_analytics/assets/64858535/2f84fa2d-caf0-472c-947d-6b4872b9915b)

https://www.tensorflow.org/tfx

![image](https://github.com/Franion03/waterpolo_analytics/assets/64858535/d8d79571-f81a-44a0-87e5-46e74fc869b0)

https://blogs.nvidia.com/blog/what-is-mlops/

## Data
the dataset can be fetch from: 
https://images.cv/dataset/water-polo-image-classification-dataset
https://universe.roboflow.com/chris-kreienkamp/water-polo

### Data classification and annotation
An overview of the annotation process will be resumed here

## Pipeline
We're going to have so much fun building pipelines to show while pushing the code! This is going to be a great way to get a working solution up and running. 
https://www.tensorflow.org/tfx/guide/understanding_tfx_pipelines



## Ensemble Learning
Now for the fun part! We're going to put all the models together.
https://aryanbajaj13.medium.com/ensemble-models-how-to-make-better-predictions-by-combining-multiple-models-with-python-codes-6ac54403414e



## Data crunching

## Deployed architecture
We've got a great opportunity to deploy all the models in the right way and integrate them into a proper cloud solution, wrapping all the parts in their own Kubernetes cluster.
