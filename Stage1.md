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
      "actions":{"__type":"ndarray","shape":[10],"order":"C","dtype":"int64","npyfile":"openaigym.trace.0.50832.ep000000005.bin","npyoff":0,"size":80},
      "observations":{ "__type":"ndarray","shape":[11,4],"order":"C", "dtype":"float64","npyfile":"openaigym.trace.0.50832.ep000000005.bin","npyoff":80, "size":352},
      "rewards":{ "__type":"ndarray","shape":[10],"order":"C","dtype":"float64","npyfile":"openaigym.trace.0.50832.ep000000005.bin","npyoff":432,"size":80}
    },
    {
      "actions":{ "__type":"ndarray","shape":[26],"order":"C","dtype":"int64","npyfile":"openaigym.trace.0.50832.ep000000005.bin","npyoff":512,"size":208},
      "observations":{......
```
```
{"batches": [{"first": 0, "len": 5, "fn": "openaigym.trace.0.50832.ep000000000.json"}, 
{"first": 5, "len": 5, "fn": "openaigym.trace.0.50832.ep000000005.json"}]}
```
## Step 2
- [ ] Autoencoder by Tensorflow


## Step 3
- [ ] Display features clusters via t-SNE 