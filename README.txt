NOTE: *.HLP files are no longer supported by WINDOWS 11. The MSG_APP_DOC.pdf file contains all contents of the MSG_APP_DOC.HLP file. 

PRT ver 2.22 
============

Copyright 2014, by Anthony Almudevar, University of Rochester

The main application is in the executable file msg_proj.exe. There is no installation procedure, just make sure it is in the same directory as MSG_APP_DOC.HLP.

Note that the WINDOWS help file utility seems to have undergone some changes in the last few versions of the OS (from XP to VISTA to W7) and might not be compatible. If you can't use it, there is a PDF file with the same contents (MSG_APP_DOC.pdf).

UnlikelyGenotypeExample.txt is a sample genotype file used in the QuickStart1 demo. The reason for the unusual file name is explained there. 

SampleScript.txt is a sample script file. See item (2) below.

msg_proj_memory_settings_example.txt is a sample memory management file. See item (3) below. The default memory settings can be changed by placing a file named msg_proj_memory_settings.txt in the PRT directory. The file msg_proj_memory_settings_example.txt included in the distribution gives the correct format for the various memory settings. See documentation for more details. 

QuickStartTask1.pdf, QuickStartTask2.pdf and QuickStartTask3.pdf are designed to get you using PRT 2.22 in a few minutes (doing estimation, simulations and batch script processing, respectively). 


New to Version 2.22
===================

(1) Genotype errors. PRT 2.22 will attempt to flag genotypes as possibly in error. These are replaced as missing, and the partition re-estimated. To use this feature, enter two values in the Genotype Error Iteration panel (leaving both values equal to 0 turns off this feature). The Maximum Errors Per Locus value represents the maximum number of genotype errors permitted per individual. Values of 1 or 2 worked well in initial tests, with larger values for larger numbers of loci. This feature is more effective when several iterations are permitted. A value of 10 for Number of Error Iterations worked well in initial tests. See documentation for more details. 

(2) Run Script. PRT 2.22 now supports batch processing. A text file containing PRT commands can be loaded and run in batch mode. See documentation, or QuickStartTask3.pdf.


(3) Improved memory management. PRT 2.22 is able to pre-allocate specific amounts of memory specified by the user. See documentation for more details.   

