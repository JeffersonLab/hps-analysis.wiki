# Using TTree directly from Python

This is a relatively easy way to explore what is in a flat ntuple style ROOT file. It works very well and it is very fast for simple histograms of items that are directly available in the ntuple. When you get to more complicated histograms that require calculations to produce the numbers that you want to fill the histogram with, I highly recommend that you try to write a loop ([[Python Loops|PythonCodeLoop]]) or better and faster, learn about [[RDataFrame|PythonRDateFrame]].

