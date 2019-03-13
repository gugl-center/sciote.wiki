To predict the author of the message, simply run the command (while being in virtualenv):

```sh
python src/main.py predict MODEL MESSAGE
```

where `MODEL` is the name of a model file (see output of [training](training)) and `MESSAGE` is your message

After execution the program will output the probabilities of who wrote the message.