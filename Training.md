To train the net on chat data, simply run the command (while being in virtualenv):

```sh
python main.py train -a AMT -q QUOT
```

where `AMT` is the amount of people you want to classify amongst (default: 5), `QUOT` is the relation between training and testing dataset sizes (default: 0.5, i.e. 50:50)

After execution the program will save the compiled model and required metadata in a folder located in _config/_