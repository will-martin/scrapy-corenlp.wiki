### Welcome to the scrapy-corenlp wiki! 
## **Forked from vu3jej **.

12/29/2017 NLTK 3.2.5 deprecated the Stanford components. References to replacement functionality needs investigation of the origin of the new code (architecture, design, implementation, accuracy, coverage, timings.).

Additionally the scrapy-corenlp code as forked instantiates a new JVM for every java invocation. While this demonstrates functionality, it is so far from Enterprise production bp, that it deserves a hard redesign. Whether this is consistent with the performance of the replacement functionality in NLTK >= 3.2.5 remains to be seen.
