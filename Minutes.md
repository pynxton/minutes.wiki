17 March 2015
====================

Talks
------
* Interesting tools to look at 
  * http://shop.oreilly.com/product/9780596529321.do
  * biopython, 
  * bx-python, fast for sequencing/genome-scale analyses
  * biocore
  * gregcaporaso
  * parklab/refinery-problem
  * galaxy 
  * bcbio-nextgen / chapman brad
  * seandavi: 
  * etetoolkit.org
  * cogent
  * bioservices
  * qiime
  * pysces
  * pysb
  * escher: metabolic / coursera
  * GFF3
  * flotilla
  * theano/scikit-learn
  * just type bioinformatics on github -> 100s of projects
* explanation of this [bioservices notebook](http://nbviewer.ipython.org/github/bioservices/notebooks/blob/master/biomart/ensembl.ipynb)


24 Feb
=========

Some tasks
-------------
Should use Pandas/matplotlib if possible



* How to read/write:
   * [ ] BAM files
   * [ ] SNPs
   * [ ] CNV
   * [ ] VCF files 
* [x] Visualisation of sequences. Possible extension of pybamview using matplotlib instead of web browser. Could be histograms  (**Taken by DLR**)
* [ ] Simple (or complex, up to you) Gene Expression Analysis
* [ ] PDB format: how to read it, visualise the protein in 3D
* [ ] How to create phylogenetic tree: creation and display
* [ ] Extract protein (or gene) interactions from a given database (e.g., KEGG) and create a Network
  (e.g., networkx/igraph). Compute standard metrics (e.b. betweeness) 
*  Provide a file with standard mapping identifiers ? Focus on either
    * [ ] protein
    * [ ] drug
    * whatever else ? 
* [ ] Tools to perform permutation/randomisation of flat files of annotations. 
* [ ] How to display DNA sequence in a graph format.

   


17 Feb
=============
Attendance: 12

* Overview of plotting libraries in Python by Thomas C. 
* Talk on Seaborn by Marco P.

See https://github.com/pynxton/lightning-talks/tree/master/2015 for the files:
*  	2015_feb_cokelaer_vizpython.pdf
*	2015_feb_marco_galardini.html 

3 Feb 2015
===========

* coding session in pairs around Pandas

27 JAn 2015
=============

* Session about Pandas:
    * Watched this videos http://pyvideo.org/video/2551/a-visual-guide-to-pandas about Pandas data structure and main functions to manipulate dataframes (merge, concat, ...)
    * General discussions around Pandas

20 Jan 2015
=============

* pyvideo selections
    * xml 
    * machine learning: (scikit-learn)
    * ipython notebook (display and widget)
        * http://pyvideo.org/video/2743/fundamentals-of-the-ipython-display-architecture (4 hours) based on https://github.com/ipython/ipython-in-depth/commit/25cdb68c
        * to    8:00   machine setup and local/real-time help
        * to   32:00   iPython intro and familiarisation
        * to 1:03:00   output format types and how they work
        * to 1:11:00   security, client (JS) and server (Python)
        * to 1:17:00   break
        * to 1:35:00   exercise on displaying images, including animations
        * to 1:43:00   exercise on SoundClound, JSON representation, Gist access
        * to 2:00:00   matplotlib, drawing Gaussians, defining a formatter for a type
        * to 2:13:00   custom display logic
        * ...high level widgets, interactivity
    * ipython + visualisation: http://pyvideo.org/video/2211/dynamic-visualisation-in-the-ipython-notebook
    * Pandas. there is a nice intro that could be shown at http://pyvideo.org/video/2551/a-visual-guide-to-pandas

* get a git/github tutorial
* organise a talk session on python/javascript toolshttp://www.sanger.ac.uk/
* send general email to all@ebi, all@sanger
* 

13 Jan 2015
=============

* General discussions about the group 
* (temporary logo for the github)
* 

9 Dec 2014
=============

* general coding session and design of tools/software to benchmark code for the challenge.



2 Dec 2014
=================
**Attendance**: 11

* A talk about accessing Ensembl REST API from Bioservices (Thomas C.) and discussion about Ensembl
  See http://nbviewer.ipython.org/github/bioservices/notebooks/blob/master/ensembl/Ensembl.ipynb
* A talk about Django Framework from Anton P.  See https://github.com/pynxton/lightning-talks/tree/master/2014
* Discussions about next meetings: 
    - keep the short talks in the futures.  
    - alternate session on talks and coding sessions
    - ideas of talks from external people 
    - no session the 18th of December. We'll start back in January with a coding session.


25 Nov 2014
==============
**Attendance** : 6

* Today we had a code review on the DNA reverse complement on large file
* General dicussions around python modules for databases
* API to be provided to ease code comparison




18 Nov 2014
===============
**Attendance** : 10 

- General discussions/ question/answers
- Talks:
    - Overview of Celery (Irina) explaining how to use Celery for task management with examples and application to its usage on Sanger LSF cluster and tutorial. See http://www.celeryproject.org/ for details
+ GUI to check status of workers/tasks and so on


- Challenges:
    - dna complement challenge added by Alistair https://github.com/pynxton/challenges/tree/master/reverse_complement
    - kmer discussion postpone for next week

- discussions about organisation. 
    - we will alternate talks and coding sessions in the future 
- Interesting linkg discussed about : http://nbviewer.ipython.org/github/idekerlab/cy-rest-python/blob/develop/basic/CytoscapeREST_Basic2.ipynb

11 Nov 2014
===============

- General discussions/ question/answers

4 Nov 2014
===============
**Attendance** : 6 and a few apologies for absence c (below 5, I will not write it down ;-) )

- General discussions/ question/answers
- Challenges:
    - kmer discussion (postponed for next week)
    - dna complement: overview of different strategies using BioPython, Cython, pure C, pure Python, Pandas and so on.
    - discussions about organisation. 
        - Please us https://github.com/pynxton/challenges to enter new challenges.
        - Possible proposal: organise people in pairs (beginner/advance) to tackle challenges.
        - Hall of Fame ?
- Future meetings could also include coding session ?


28 Oct 2014
===============
**Attendance** : 10 and a few apologies for absence

- Round table for newcomers
- Lightning talks
    - Peter: OVerview of Python libraries related to network/graph analysis. There was lots of information here. We've seen advantages and drawbacks of some of them: networkx/igraph/graph_tool.
We've also seen less known packages such as rexter, neo4j. Discussions were also about machine learning tools such as scikit-learn / theano / pylons. 

- General discussions 
    - Python challenges: you may start to propose some challenges to the groupd from simple ones to more complicated ones. We've discussed a simple caes (DNA complement) but also more complex ones (DNA graph representation). Stay tuned for more information to come
    - Various information related to the meeting have been circulated to the group (e.g., San Diego bioinformatics course)


21 Oct 2014
===============
**Where:** EBI courtyard

**Attendance**: 12

- Round table 
- Lightning talks
    - Thomas: BioServices overview. [See this notebook](http://nbviewer.ipython.org/github/pynxton/lightning-talks/blob/master/2014_oct_cokelaer_bioservices.ipynb)

- General discussions 
    - The Python course on the campus has started last Thursday (16th Oct) on basics introduction about Python. Next session (23d of October) will keep going with data structures and programming. Info will be posted on the mailing list.
    - Discussions about sharing code. We gave a quick overview https://github.com/biokit/biokit which has been started to gather common piece of code that could be useful for everybody to solve biological problems.
    - Discussions about proposing challenges in Python. [rosalind](rosalind.info) was discussed about
    - Discussions about the Pynxton mailing lists. We've reached 100 registered users! 

Proposed topics for future discussions:

- web framework
- on networks
- machine learning. 
- git usage






14th Oct 2014
==============

**where**: EBI south building, courtyard room.

**Attendance**: 15

- Round table (what's new and/or quick introduction) 5-10 minutes
- Lightning talks
  - christof's talk [vbmfa talk (notebook)](http://nbviewer.ipython.org/github/pynxton/lightning-talks/blob/master/2014_oct_angermueller_vbmfa/2014_oct_angermueller_vbmfa.ipynb)
  - Marco on "offline" ipython notebooks for reproducible research [ipython offline pdf](https://github.com/pynxton/lightning-talks/blob/master/2014_oct_galardini_reproducible.pdf)
  - MatthewR about REST [notebook link](https://github.com/pynxton/lightning-talks/tree/master/2014_oct_mr13_pythonrestapi)
  - MatthewA [transposing a large non-sparse matrix without fixed width fields](https://github.com/mcast/text-matrix-transpose)
- General discussions 
   - beginner course starting on 16th of October 4pm Meadow room.

7th Oct 2014
==============

**where**: EBI south building, courtyard room.

**Attendance**: 20

- round table
- lightning talks
    - cython talk within ipython notebook [here](https://github.com/pynxton/lightning-talks)
      magic extension covering: lprun, timeit, cython (option -a). General discussions, numpy, numba, ...
    - Talk on integrated C lib within python with ctypes. 2 examples used to illustrate ctypes were shown including the readdir implementation (faster version of os.walk not provided with python standard module ) 
- general discussions
   - beginner course starting on 16th of October 4pm. place to be announced
   - format of lightning talks. shorten talks ? mix feeling
   - use github pynxton to add talks. 
   - next talks includes Crhistof's talk. more to be announced
   - San diego course for beginners is a good starting point
   - idea for future talk: list of common python or design pattern errors

**next meeting 14/10 courtyard 12.45**


30 Sept 2014
==============
Where: EBI south building, courtyard room.

When: 12.45

Attendance: 14

- lightning talks
    - introduction to standard scientific package via ipython notebook (Peter C)
      [notebook](https://github.com/pynxton/lightning-talks/blob/master/ipython_intro.ipynb) or [nbviewer](http://nbviewer.ipython.org/github/pynxton/lightning-talks/blob/master/ipython_intro.ipynb)
    - virtualenv demonstration/talk (simon). If interested, please have a look at the official [virtualenv doc](http://virtualenv.readthedocs.org/en/latest/)
    - Networkx and CellNopt (thomas C) [notebook](https://github.com/pynxton/lightning-talks/blob/master/2014_oct_cokelaer_networkx.ipynb) or [nbviewer](http://nbviewer.ipython.org/github/pynxton/lightning-talks/blob/master/2014_oct_cokelaer_networkx.ipynb)
    - matplotlib/mpld3 (Thomas C) [notebook](https://github.com/pynxton/lightning-talks/blob/master/2014_sept_cokelaer_mpld3.ipynb) or [nbviewer](http://nbviewer.ipython.org/github/pynxton/lightning-talks/blob/master/2014_sept_cokelaer_mpld3.ipynb)

- General discussions took place around the lighting talks: (pandas, editor for refactoring, ....)

- Next meeting: 
  - See [next](https://github.com/pynxton/minutes/wiki/Next-meeting) meeting page
  - preliminary agenda: lightning talks (C integration / Cython)



23 Sept 2014
==================
Where: EBI south building, courtyard room.

When: 12.45

Attendance: 27

- Round table
- Introductory talk by Thomas Cokelaer about Python language. 
- Introductory talk by Peter Clarke on IPython notebook interface with javascript and webGL
- Information about various scientific and visualisation packages provided (e.g., pandas, matplotlib, jupyter, biojs, biokit, ...) 

- Lighting talks
    - Alan https://github.com/pynxton/lightning-talks/blob/master/Alan_LT.pdf
    - Irina https://github.com/pynxton/lightning-talks/blob/master/irina-python-users-presentation.pdf about SERAPIS, Celery and REST APIs in Python
    - Iain https://github.com/pynxton/lightning-talks/blob/master/ib5_python_20140923.pdf presented an example of a complete python software (test/user interface) to check SNP name consistency

- General discussions took place around the lighting talks:
    - LSF usage at EBI and SANGER
    - testing with unitest, nosetests, pyham crest, pytest
    - object-oriented approach vs functional

- Next meeting: 
  - Tuesday 30 12.45 courtyard room 
  - preliminary agenda: lightning talks and possibly a discussion about virtualenv or equivalent tool ?
  - setting up an anaconda environment on your laptop or Unix home directory
  - Introduction to Scientific Python stack with example notebook

