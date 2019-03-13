To train the net on chat data, simply run the command (while being in virtualenv):

```sh
python src/main.py train CHAT_FILE.txt -a AMT -q QUOT
```

where `AMT` is the amount of people you want to classify amongst (default: 5), `QUOT` is the relation between training and testing dataset sizes (default: 0.5, i.e. 50:50)

After execution the program will save the compile model and required metadata in two files — `.h5` and `.pickle` — located in _src/config/_