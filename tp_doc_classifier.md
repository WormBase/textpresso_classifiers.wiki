This executable program is written in Python3 and can be used to train a binary classifier for pdf or CAS files, save it to file, and use it to classify new documents.

To execute it, run it from the command line:

```bash
$ python3 tp_doc_classifier.py -h
```
The detailed documentation of the arguments that can be passed to the program is included in the help page of the program.

These are some example use cases for the program.

## Train a classifier from a set of pdf files
First of all, the documents must be placed in one directory with two sub-directories, the first named "positive" and containing positive samples, and the second named "negative" for negative ones. Then, the directory can be passed as a parameter to the program with the option -t (train):

```bash

```