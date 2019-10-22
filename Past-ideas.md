### Download videos
```
from Stage1 import *
x = GetVideos(0,"",0)
type(x.videoClips[0])
cv2.imshow('frame 50', x.videoClips[0][49])
cv2.waitKey()
```
## How I used the gym_recording.wrappers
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

## Activation Map:Grad-CAM
This script is in the draft folder.
- [x] Used pertained model: VGG19 to get the gradient mask (will train with attention)

[Ref](https://medium.com/@stepanulyanin/implementing-grad-cam-in-pytorch-ea0937c31e82)

[REf2](http://www.hackevolve.com/where-cnn-is-looking-grad-cam/)

[VggLayers](https://au.mathworks.com/help/deeplearning/ref/vgg16.html;jsessionid=18dbbdad58a37c00641c807a9d67)

<img src="https://github.com/Remosy/DropTheGame/blob/master/img/cam.jpg" >