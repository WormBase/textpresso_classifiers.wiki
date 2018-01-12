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
## Use the classifier on new documents

To predict the classes of a set of documents, use the option -p (predict) and pass a path to a directory containing a set of pdf or CAS files:

```bash
$ python3 tp_doc_classifier.py -t /path/to/training/dir -p /path/to/new/docs
WBPaper00035228.pdf\t1
WBPaper00045669.pdf\t0
```

Where the directory /path/to/new/docs contained the files WBPaper00035228.pdf and WBPaper00045669.pdf. The output of the program in this case is, for each document to classify, a line with the file name and the predicted class, separated by tab.

