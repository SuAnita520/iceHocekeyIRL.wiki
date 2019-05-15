# Steps
1. retrieve raw Gym videos by "**GetVideos**"
2. train a self-learning model by "**LearnVideos**"
3. visualise training results by "**ViewVideoModels**"
***

## Step 1.0
### SavedVideo
- [x] collect video clips in a given folder path
* 24.Mar: 4D matrix [R,G,B,160,210,_k_-Frames]
  * Lanczos ?(Image resize [Ref](https://superuser.com/questions/375718/which-resize-algorithm-to-choose-for-videos))
- [x] convert the videos into np array

### Test
```
from Stage1 import *
x = GetVideos(0,"",0)
type(x.videoClips[0])
cv2.imshow('frame 50', x.videoClips[0][49])
cv2.waitKey()
```
## Step 1.1
- [x] collect video clips with actions and rewards by gym_recording.wrappers
```
from Stage1.getVideoWAction import *
x = GetVideoWAction("IceHockey-v0")
x.replay("/Users/remosy/Desktop/openai.Demo_gym.1557081176.625767.51272")
```

Got Json Trace (example):
```
{
  "episodes":[
    {
      "actions":{"__type":"ndarray","shape":[1,0], "order":"C","dtype":"float64","npyfile":"openaigym.trace.0.73364.ep000000000.bin","npyoff":0,"size":0
      },
      "observations":[{"__type":"ndarray", "shape":[210,160,3],"order":"C","dtype":"uint8","npyfile":"openaigym.trace.0.73364.ep000000000.bin","npyoff":0,"size":100800}],
      "rewards":{"__type":"ndarray","shape":[1,0],"order":"C","dtype":"float64","npyfile":"openaigym.trace.0.73364.ep000000000.bin", "npyoff":100800,"size":0}
    },
    {
      "actions":{"__type":"ndarray","shape":[4354],"order":"C","dtype":"int64", "npyfile":"openaigym.trace.0.73364.ep000000000.bin","npyoff":100800,"size":34832
      },
      "observations":[...
```
```
{"batches": [{"first": 0, "len": 2, "fn": "openaigym.trace.0.73364.ep000000000.json"}, 
{"first": 2, "len": 1, "fn": "openaigym.trace.0.73364.ep000000002.json"}]}
```
<img src="https://github.com/Remosy/DropTheGame/blob/master/img/replay.gif">

## Step 2.1 Preprocess video frames
- [x] Crop, Resize, Normalise, reduce frames(?)

## Step 2.2 Activation Map:Grad-CAM
- [x] Used pertained model: VGG19 to get the gradient mask (will train with attention)

[Ref](https://medium.com/@stepanulyanin/implementing-grad-cam-in-pytorch-ea0937c31e82)

[REf2](http://www.hackevolve.com/where-cnn-is-looking-grad-cam/)

[VggLayers](https://au.mathworks.com/help/deeplearning/ref/vgg16.html;jsessionid=18dbbdad58a37c00641c807a9d67)

<img src="https://github.com/Remosy/DropTheGame/blob/master/img/cam.jpg" >

## Step 2.3 Multiple Objects Tracking
 
[MOT OpenCV - easy](https://www.learnopencv.com/multitracker-multiple-object-tracking-using-opencv-c-python/)

[Long-term SORT Tracking](https://arxiv.org/abs/1703.07402)

[?? Atari](https://wulfebw.github.io/assets/CS221_Final_Paper.pdf)
Track: 2 red players, 2 green players and 1 ball. 
Get: temporal difference of players' position, distances between players, distances between ball and each players.


## Step 3
- [ ] Display features clusters via t-SNE 