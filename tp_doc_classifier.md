This Python3 executable file can be used to train a binary classifier for pdf or CAS files, save it to file, and use it to classify new documents.

To execute it, run it from the command line:

```bash
$ python3 tp_doc_classifier.py -h
```
The detailed documentation of the arguments that can be passed to the script is included in the help page of the program.

These are some example use cases for the program:

## Train a classifier from a set of pdf files
First of all, the documents must be placed in one directory with two sub-directories, the first named "positive" containing positive samples, and the second named "negative" for negative ones. Then, the path to the directory has to be passed as a parameter to the program with the option -t (train):

```bash
$ python3 tp_doc_classifier.py -t /path/to/training/dir -c /path/to/file/to/save
```

Note that the trained classifier is not saved to file by default. The option -c is used to save the classifier.

## Train and test a classifier

By passing the option -T (test) to the program, the classifier is automatically trained using a random subset of 80% of the training set and is tested on the remaining 20% documents. The program returns the precision, recall and accuracy of the model calculated on the test set, separated by tab:

```bash
$ python3 tp_doc_classifier.py -t /path/to/training/dir -T
0.9\t1.0\t0.95
```
