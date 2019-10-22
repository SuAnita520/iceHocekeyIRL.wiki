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

# Install Anaconda
[Website](https://www.anaconda.com/distribution/#download-section) (Follow the instruction from this link)

# Set Up via Anaconda
Open the "Environments", click the "Play" button, then click the ▶️ to go to "Terminal": 
## pip
```
pip install gym
Pip install gym_recording
pip install -e '.[atari]' #or: pip install gym[atari]
Pip install pygame
pip install mat4py #convert python data to Matlab data
pip install box2d
pip install box2d-py
```
The packages installed by "pip" are in _/Applications/anaconda3/lib/python3.6/site-packages_
## conda
```
conda install -c akode gym
conda install -c conda-forge opencv
```
## brew
```
brew install swig
```
_You could install other packages according to errors returned_
# Test
```
import gym
env = gym.make('IceHockey-ram-v0')
env.reset() #return 128 ram elements
env.render() #return game frame
```
* "Reshape": change matrix dimension (e.g 3D <==> 2D)
* "Transpose": reverse matrix in diagonal direction
* "Permute": change matrix order of rows and columns
```
import gym
import scipy.io as sio
import matplotlib.pyplot as plt
env = gym.make('IceHockey-v0')
x = env.reset() #return array[210,160,3]
data = x.reshape(3,-1) #size=>3x33600
a = {'x':data[0],'y':data[1],'z':data[2]}
#data = x.reshape(-1,3)#size=>33600x3
#a = {'x':data[:,0],'y':data[:,1],'z':data[:,2]}
#sio.savemat('/*YOUROWNPATH*/iceHockey.mat',a)
sio.savemat('/Users/remosy/Desktop/DropTheGame/Matlab/iceHockey.mat',a)
env.render() #return game frame 
```
OR with "transpose"
```
data = x.transpose(2,0,1).reshape(3,-1) #size=>3x33600
#data = x.transpose(2,1,0).reshape(3,-1) #size=>3x33600,reverse the image
#**data = x.transpose(1,0,2).reshape(3,-1) #size=>3x33600, got mix RGB layer image
a = {'x':data[0],'y':data[1],'z':data[2]}
sio.savemat('/Users/remosy/Desktop/DropTheGame/Matlab/iceHockey.mat',a)
```

### Display img on Matlab
* _Matlab ask for size MxNx3 for RGB image_
   * thus the last row size is always size"3", permute is used to change shape of a matrix
   * Original shape of "A" is 3x160x210, to satisfy with Matlab, it will be permuted to 210x160x3 
```
A = [x;y;z]; #the size of "a" got from above codes is always 3x33600 
B = permute(reshape(A,3,160,210),[3,2,1])
#B = permute(reshape(A,3,160,210),[3,2,1])# work with x.transpose(2,1,0) to get reverse
#**B = permute(reshape(A,3,210,160),[2,3,1]);#work with x.transpose(1,0,2) to get mix RGB
imshow(B)
```