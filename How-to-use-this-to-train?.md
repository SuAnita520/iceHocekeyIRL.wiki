1. Collect game-play records by gym.record_wrapper
2. Extract state, action, reward from above records
3. Edit parameters in "GAIL" folder.
4. Use "Start.py" to train models in sequence

**Start.py --- main function**

For example, each model uses 40 iterations, "True" means that model uses extra samples (generated during the training) to train, "False" means that model uses our own expert's data to train:
```
IH = IceHockey()
IH.getInfo(IH.env0)
IH.trainGAIL(True, "img", 40)
torch.cuda.empty_cache()
IH.trainGAIL(True,"loc",40)
torch.cuda.empty_cache()
IH.trainGAIL(False, "loc", 40)
torch.cuda.empty_cache()
sys.exit(0)
```