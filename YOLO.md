### Detect the image inside the darknet folder:
```
./darknet detector test cfg/IH2.data cfg/IH25.cfg cfg/IH25_150000.weights data/4437.jpg
```
## IH25.data
Users can use any path for the "train", "valid", "names" and "backup". "backup" is used to save training weight, when users train their own YOLO detector with this configuration file.
```
classes= 5
train  = cfg/train.txt
valid  = cfg/val.txt
names = cfg/IH2.names
backup = backup/
```

## IH2.names
This file includes the labels for the 5 game sprits
```
oppWstk
opp
ball
plyWstk
ply
```
