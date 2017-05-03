# Overview
Spew2synthia is a tool for translating the output of the [SPEW](http://stat.cmu.edu/~spew) synthetic ecosystem generator (SEG) into the [format](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats) outputted by the [[Synthia|Terminology#synthia]] SEG. SPEW, written by researchers at the [statistics department of Carnegie Mellon University](http://stat.cmu.edu), is the successor to the Synthia SEG developed by [Research Triangle Institute (RTI)](https://www.rti.org). SPEW provides several enhancements over Synthia including additional algorithmic methods for generating populations, options for placement of households, worldwide coverage and customized ecosystems through a native [R](https://en.wikipedia.org/wiki/R_(programming_language)) library.  

The objective of this translation is to allow SPEW synthetic ecosystems to be used directly by Synthia-compatible disease transmission simulators such as [[FRED|Terminology#fred]] or [[PHIL|Terminology#phil]].  

Translated results (Synthia synthetic ecosystems) are available on the [Olympus Cluster](https://www.psc.edu/resources/computing/olympus) and via the [MIDAS Digital Commons (MDC)](http://epimodels.org/apps/mdc).

# Contents
- [[How it work|spew2synthia]]
- [How to reproduce the translation](https://github.com/midas-isg/spew2synthia/blob/master/README.md)
- [[Issues with PHIL|Issues-with-PHIL]]
