# Dataset notes

## Challenge
The dataset is relatively challenging, with a small amount of data per-class. Consider the task of predicting the following: a Golf 7 ![7](https://github.com/GerardWalsh/car-dataset/blob/master/train/7/205.jpg?raw=true) & a Golf 7.5![7.5](https://github.com/GerardWalsh/car-dataset/blob/master/train/7_5/902.jpg?raw=true). 
## Car pose
When initially starting this project, front, rear and side profile images were collected. Side profile images were disregarded after some initial testing, as the model did not generalize well. These data points were deemed to not be discriminative and once removed, the model generalized better. These data points will be re-added once the model can generalize well on frontal and rearward images. Another option is to add the task to the classifier: y = [pose, model] where pose could be front, rear, side-profile. 

## RGB woes
An investigation that needs to be made is what the count of car colors are per class - the model could be over-fitting to this feature. An interim fix could be to convert the images to greyscale and broadcast the greyscale channel to match an input depth of 3. Once this has been completed and depending on the results, we could try multi-task learning (y = [car model, color]) to update the models learning outcomes. 

## Class balance
Classes are relatively balanced with count of 60, 68, 83, 89 for Golf 5, 7.5, 7 and 6 respectively. 