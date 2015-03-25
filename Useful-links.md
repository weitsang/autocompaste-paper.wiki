####Tesseract vs OpenCV for OCR
http://stackoverflow.com/questions/11489824/how-do-i-choose-between-tesseract-and-opencv
#####Gist: 
Choose Tesseract as it is developed and maintained by Google specifically for OCR. Is a dedicated OCR engine. OpenCV allows for only basic OCR manipulations/use cases. 

####OpenCL vs CUDA
http://wiki.tiker.net/CudaVsOpenCL
http://streamcomputing.eu/blog/2011-06-22/opencl-vs-cuda-misconceptions/
#####Gist: 
Both are equally good with CUDA having better support in templates and libraries. 

####Getting started with GPU computing
http://www.thebigblob.com/getting-started-with-opencl-and-gpu-computing/

####Confusion on CUDA, OpenCL, C++ AMP
http://stackoverflow.com/questions/10303390/confusion-on-cuda-opencl-and-c-amp
http://msdn.microsoft.com/en-us/library/hh265137.aspx

####Using CUDA for Intel HD Graphics 5000 - MacBook Air
http://stackoverflow.com/questions/8193242/can-i-run-cuda-on-intel

####OpenCL OpenGL support for MacBook Air
http://support.apple.com/kb/HT5942

####OpenCL vs OpenGL
http://stackoverflow.com/questions/7907510/opengl-vs-opencl-which-to-choose-and-why

####E-Book editors for extraction of certain chapters from books
http://ebooks.stackexchange.com/questions/1069/how-can-i-extract-some-chapters-or-sections-from-an-ebook-into-a-new-one
https://github.com/user-none/Sigil
http://www.mobileread.com/forums/showthread.php?t=178799

####Avoid speed/accuracy tradeoff OCR using 6 algorithms
http://www.csc.villanova.edu/~mdamian/Past/csc3990fa08/csrs2008/07-csrs2008-AJPalkovic.pdf

####OpenCL Tutorial
http://developer.amd.com/tools-and-sdks/opencl-zone/opencl-resources/introductory-tutorial-to-opencl/

####POSIX Tutorial
https://computing.llnl.gov/tutorials/pthreads/#Thread

####OpenCV with Xcode
https://gist.github.com/balazspete/6982565

####OpenCV with Eclipse CDT
http://docs.opencv.org/doc/tutorials/introduction/linux_eclipse/linux_eclipse.html

####Using CPU to increase efficiency of Image Processing
http://thesai.org/Downloads/Volume4No12/Paper_7-High_Performance_Color_Image_Processing_in_Multicore_CPU_using_MFC_Multithreading.pdf
#####Gist
The entire image data is partitioned into equal blocks and copy of the algorithm is applied on each block using separate worker thread.

####Cocoapods
http://stackoverflow.com/questions/22261124/what-is-cocoapods

####OpenCL in Xcode
https://developer.apple.com/library/mac/documentation/Performance/Conceptual/OpenCL_MacProgGuide/XCodeHelloWorld/XCodeHelloWorld.html#//apple_ref/doc/uid/TP40008312-CH10-SW2

####OpenCL on OS X Basics
https://developer.apple.com/library/mac/documentation/Performance/Conceptual/OpenCL_MacProgGuide/TheOpenGLWorkflow/TheOpenGLWorkflow.html#//apple_ref/doc/uid/TP40008312-CH5-SW1

####Identifying parallelizable routines
https://developer.apple.com/library/mac/documentation/Performance/Conceptual/OpenCL_MacProgGuide/IdentifyingParallelizableRoutines/IdentifyingParallelizableRoutines.html#//apple_ref/doc/uid/TP40008312-CH9-SW1

####Getting started on OpenCL
https://anteru.net/2012/11/03/2009/

####Identifying text in images for content based search
http://infoscience.epfl.ch/record/33338/files/EPFL_TH2863.pdf

####This article suggests that using multiple CPU cores for OCR will increase execution speed
http://www.aiim.org/community/blogs/expert/what-it-should-know-when-preparing-for-ocr

####Enable OpenCV and Tesseract to work together in an Xcode project
http://stackoverflow.com/questions/16323316/tesseract-ocr-3-02-with-libc

####AutoComPaste Paper
http://www.shengdongzhao.com/publication/autocompaste-auto-completing-text-as-an-alternative-to-copy-paste/

####OCR with GPU
http://www.cs.uky.edu/~raphael/grad/keepingCurrent/reed-ocr.pdf

####Literature review papers on OCR
http://www.ijarcsse.com/docs/papers/Volume_4/5_May2014/V4I5-0677.pdf
http://www.cisjournal.org/journalofcomputing/archive/vol4no6/vol4no6_2.pdf
http://www.freepatentsonline.com/8755604.pdf - Improve speed and accuracy using shape similarity methods
http://www.academia.edu/3732087/A_survey_of_modern_optical_character_recognition_techniques - Survey on modern OCR techniques
#####Accuracy
http://www.gpo.gov/pdfs/fdsys-info/documents/WhitePaper-OptimizingOCRAccuracy.pdf
http://ciir-publications.cs.umass.edu/getpdf.php?id=1104

####Compiling gcc libraries
http://www.ntu.edu.sg/home/ehchua/programming/cpp/gcc_make.html

####Introduction to Parallel Computing
https://computing.llnl.gov/tutorials/parallel_comp/#Abstract

####Article on detecting blocks of text 
http://answers.opencv.org/question/27411/use-opencv-to-detect-text-blocks-send-to-tesseract/
http://stackoverflow.com/questions/21442986/use-opencv-to-detect-text-blocks-to-send-to-tesseract-ios

####Answer to question on how to split page into blocks of text
http://stackoverflow.com/questions/27298065/parallelise-ocr-by-sending-blocks-paragraphs-of-text/27298938#27298938

####What Tesseract does internally to improve the quality of recognition
https://code.google.com/p/tesseract-ocr/wiki/ImproveQuality

####Detailed explanation of what happens when a C++ program is built
http://stackoverflow.com/questions/6264249/how-does-the-compilation-linking-process-work

####Steps to fix linking error while compiling OpenCL on Xcode
http://stackoverflow.com/questions/7663853/why-are-my-opencl-builds-failing-on-os-x

####Reference article used in Tesseract source for Otsu's Thresholding 
http://www.ctie.monash.edu.au/hargrave/Cornall_Terry_328.pdf

####OpenMP Brief
http://openmp.org/mp-documents/omp-hands-on-SC08.pdf

###How Tesseract uses OpenCL
http://stackoverflow.com/questions/28856666/how-does-tesseract-use-opencl

###Building Tesseract with OpenCL enabled
http://supervakuum.pranays.com/2014/10/installation-instructions-for-tesseract.html