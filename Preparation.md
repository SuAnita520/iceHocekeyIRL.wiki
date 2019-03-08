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
# Test
```
import gym
env = gym.make('IceHockey-ram-v0')
env.reset() #return 128 ram elements
env.render() #return game frame
```

```
import gym
import scipy.io as sio
import matplotlib.pyplot as plt
env = gym.make('IceHockey-v0')
x = env.reset() #return array[210,160,3]
data = x.reshape(3,-1)
#data = x.transpose(2,0,1).reshape(3,-1)
a = {'x':data[0],'y':data[1],'z':data[2]}
sio.savemat('/*YOUROWNPATH*/iceHockey.mat',a)
env.render() #return game frame 
```

### Display img on Matlab
```
A = [x;y;z]
B = permute(reshape(A,3,160,210),[3,2,1])
imshow(B)
```