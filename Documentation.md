# hps-analysis code documentation

The hps-analysis code creates flat ntuple style ROOT files, which can be relatively easily analyzed in a number of different ways with either ROOT or Python (using PyROOT). The main advantage of these ROOT ntuples is that they allow for a lot of flexibility. Existing code will not break if a variable is added, or if a variable is omitted (unless of course you needed that variable.) Also, you can use these ROOT files without needing any library to read them, though for some methods of analysis the libMiniDst library can be advantageous.

The following chapters in this Wiki discuss the different ways of doing analysis with these ROOT files.

## Using C++ and/or the ROOT command line:
The following chapters show how you can analyze the data in the ROOT files with C++, in order of sophistication:
### 1. [[Using TTree directly|CppTTree]]. (TTree->Draw()).
### 2. [[Using the TTree in a code loop|CppCodeLoop]].
### 3. [[Using RDataFrame|CppRDataFrame]]

## Using Python and PyROOT and/or the ipython command line:
The following chapters show how you can analyze the data in the ROOT files with Python. Note that 
when you do ROOT analysis using Python you can often not completely forgo any C++ knowledge. Some specific operation will still require bits of C++ code. In order of code sophistication:
### 1. [[Using TTree directly|PythonTTree]] (with TTree.Draw()).
### 2. [[Using the TTree in a code loop|PythonCodeLoop]].
### 3. [[Using RDataFrame|PythonRDataFrame]]

