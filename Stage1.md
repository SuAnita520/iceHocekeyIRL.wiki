# Steps
1. retrieve raw Gym videos by "**GetVideos**"
2. train a self-learning model by "**LearnVideos**"
3. visualise training results by "**ViewVideoModels**"
***

## Step 1
### SavedVideo
- [ ] collect video clips in a given folder path
- [ ] convert the videos into np array

### LiveVideo
- [ ] extract video frames and convert them into np array by **openCV** in real-time

### Test
```
from Stage1 import *
x = GetVideos(0,"",0)
```

## Step 2
- [ ] ResNet Architecture(Autoencoder) by Tensorflow

## Step 3
- [ ] Display features clusters via t-SNE 