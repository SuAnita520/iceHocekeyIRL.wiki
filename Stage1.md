# Steps
1. retrieve raw Gym videos by "**GetVideos**"
2. train a self-learning model by "**LearnVideos**"
3. visualise training results by "**ViewVideoModels**"
***

## Step 1
### SavedVideo
- [x] collect video clips in a given folder path
* 24.Mar: 4D matrix [R,G,B,160,210,_k_-Frames]
  * Lanczos ?(Image resize [Ref](https://superuser.com/questions/375718/which-resize-algorithm-to-choose-for-videos))
- [x] convert the videos into np array

### LiveVideo
- [ ] extract video frames and convert them into np array by **openCV** in real-time

### Test
```
from Stage1 import *
x = GetVideos(0,"",0)
type(x.videoClips[0])
cv2.imshow('frame 50', x.videoClips[0][49])
cv2.waitKey()
```

## Step 2
- [ ] ResNet Architecture(Autoencoder) by Tensorflow

## Step 3
- [ ] Display features clusters via t-SNE 