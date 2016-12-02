# [Full Syllabus (original version)](https://github.com/galastrostats/general/blob/master/syllabus_galastrostats_2016.v1.pdf)

# Calendar (subject to change)

### Levels of Reading Assignment

* **Bold** = Read fully for understanding
* Plain Text = Skim for awareness
* _Italics_ = Note for future reference (read titles only or enough text to understand titles)

### Remember codes to make all the Ivezic text figures are hosted at [astroml.org](http://www.astroml.org/)
***

## Week 1: WF Aug 24/26 Intro + Sign-Up for Computer Lab Times

Reading Week 1: Ivezic 1.1, 1.2, _1.3_, 1.4, 1.4.1-1.4.2, _1.5_, _1.5.*_  [note use of * = “all” as in linux]

Class Week 1:
* Class Overview
* [Galaxies as a Population I](https://github.com/galastrostats/general/blob/master/GalaxiesasaPopulationI.pdf)
* Demos

Computer Lab Week 1: (** = best if you work with a partner)
* [Advance Prep](https://github.com/galastrostats/general/blob/master/advance-preparation.md)
* Work on one of the [linux machines for this class](https://github.com/galastrostats/general/blob/master/class-specific.md) in Chapman 134.
* [Linux Tutorial**](https://github.com/galastrostats/general/blob/master/linux.md) - Parts I+III required, II optional
* After completing the linux tutorial, create a directory for all your class work: `/afs/cas.unc.edu/classes/fall2016/astr_703_001/onyen` where "onyen" is your onyen. Do the next three tutorials from inside that directory.
* [Vi Tutorial](https://github.com/galastrostats/general/blob/master/vi.md)
* [Git and GitHub Tutorial**](https://github.com/galastrostats/general/blob/master/git-tutorial/00-contents.md)
* [Python Tutorial 1 (data analysis basics)](https://github.com/galastrostats/general/blob/master/python-data-analysis.md)

***

## Week 2: MWF Aug 29/31/Sep 2 + Assigned Lab Times

Reading Week 2: Ivezic **1.6, 1.6.1-1.6.2,** _1.6.3_, **1.7, Appendix A**, Ch. 2, _2.1.1_, 2.1.2, **2.2**, _2.3-2.4_   
[Actually download the code to make Figs. 1.9-1.12 on your machine, and look at the code!]

Class Week 2:
* [Galaxies as a Population II](https://github.com/galastrostats/general/blob/master/GalaxiesasaPopulationII.pdf)
* Guided exploration of galaxy properties with RESOLVE, ECO, sql, and python
* [Basic Stats](https://github.com/galastrostats/general/blob/master/BasicStatsI.pdf)

Computer Lab Week 2:
* [Python Tutorial 2 (programming basics)](https://github.com/galastrostats/general/blob/master/python-tutorial.md)
* Work through hands-on parts of the reading (esp. Appendix A and Figs. 1.9-1.12) in the lab
* Debug and speed up this [template code](https://github.com/galastrostats/general/blob/master/templatecode.py), consulting these [Programming Best Practices](https://github.com/galastrostats/general/blob/master/bestpractices.md)
* Choose and start mini projects -- To see an example mini-project, use the [jupyter notebook quickstart instructions](http://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/) ON YOUR LAPTOP to examine the sample jupyter notebook called `ExploreRESOLVEandECO.ipynb` in this repo, which you can run partway through if you download the `ECO_dr1_subset.csv` input file also provided in this repo. WARNING: Unfortunately, these files will be corrupted with html markup if downloaded by right clicking their file names -- possible workarounds are (1) click "raw" and right-click on the raw contents to "save as" the same filename or (2) download the entire galastrostats/general repo as a zip file, then extract the files from the zipped repo on your local machine. Once you've got the notebook running, you can figure out how to (re-)make the other data file necessary for it to run to completion, just using the instructions in the file and reasoning by analogy. Then you can design your own mini project in your own jupyter notebook. Make sure your mini project asks a question very slightly more complicated than just "what is the plot of this variable vs. that variable", and make sure it includes at least one coding idea raided from the figure codes in the textbook. NOTE: jupyter notebook will not work properly under Linux until you do the following: first the usual `unc_anaconda` and `source activate astro` then a one-time installation `conda install nb_conda_kernels`. After this, when you launch the jupyter notebook you'll get a question about a kernel choice -- just click OK and you should be all set!

***

## Week 3: WF Sep 7/9 + Assigned Lab Times

Reading Week 3: Ivezic Ch. **3, 3.1.1,** 3.1.2, **3.1.3-3.1.4, 3.2**, 3.2.1, **3.2.2, 3.3, 3.3.1-3.3.2,** 3.3.3, **3.3.4,** 3.3.5, _3.3.6-3.3.11,_ **3.4,** _3.5.*,_ **3.6, 3.6.1, 3.7** 

Class Week 3:
* [Galaxies as a Population III](https://github.com/galastrostats/general/blob/master/GalaxiesasaPopulationIII.pdf)
* More guided exploration of galaxy properties (add SDSS) -- use this [jupyter notebook](https://github.com/galastrostats/general/blob/master/Explore_BlueES0s_withECOandSDSS.ipynb) and this [input file](https://github.com/galastrostats/general/blob/master/ECO_DR1_withradec.csv)
* [Basic Stats II](https://github.com/galastrostats/general/blob/master/BasicStatsII.pdf) with [Correlation Test Demo-Tutorial](https://github.com/galastrostats/general/blob/master/correlation-test-demo-tutorial.py) using this [input file](https://github.com/galastrostats/general/blob/master/anscombe.txt)

Computer Lab Week 3:
* Tutorial ([Monte Carlo Methods](https://github.com/galastrostats/MonteCarloTutorial/blob/master/MonteCarloMethodsTutorial.md))
* Finish mini projects

***

## Week 4: MWF Sep 12/14/16 + Assigned Lab Times

Reading Week 4: Ivezic Ch. **4, 4.1, 4.2, 4.2.1-4.2.3,** 4.2.4-4.2.5, **4.2.6,**, 4.2.7-4.2.8, **4.3, 4.3.*,** _4.4_, **4.5**

Class Week 4:
* [Galaxies as a Population IV](https://github.com/galastrostats/general/blob/master/GalaxiesasaPopulationIV.pdf)
* Present mini projects: put in your personal class space on afs (`/afs/cas.unc.edu/classes/fall2016/astr_703_001/onyen`) along with any necessary input files, and email Rohan with the filenames/paths; be prepared to briefly present, stating the question asked, data used, results obtained, and coding idea raided from the textbook
* [Basic Stats III](https://github.com/galastrostats/general/blob/master/BasicStatsIII.pdf)

Computer Lab Week 4:
* Tutorials ([Interpreting Chi Squared](https://github.com/galastrostats/general/blob/master/InterpretingChi2.md), [Bootstrapping](https://github.com/galastrostats/general/blob/master/bootstrap.md))

***

## Week 5: MWF Sep 19/21/23 + Assigned Lab Times

Reading Week 5: Ivezic **4.6,** _4.6.1,_ **4.7,** 4.7.1-4.7.2, _4.7.3-4.7.6,_ 4.8, **4.8.1-4.8.2,** _4.9, 4.9.\*_, **5.1, 5.1.\*, 5.2, 5.2.1,** _5.2.2-5.2.4,_ **5.3, 5.3.\*, 5.4,** 5.4.\*, **8.11, 8.11.1-8.11.4**

Class Week 5:
* [Basic Stats III continued](https://github.com/galastrostats/general/blob/master/BasicStatsIII.pdf) with discussion of [this code](https://github.com/galastrostats/ModelFittingTutorial/blob/master/paramfit2_nrun.py)
* Go over labs completed in prior weeks

Computer Lab Week 5:
* Tutorials ([Model Fitting: Frequentist and Bayesian Approaches](https://github.com/galastrostats/ModelFittingTutorial/blob/master/fitting_parameters_tutorial.md); [Fitting Choices in the Frequentist Paradigm](https://github.com/galastrostats/ModelFittingTutorial/blob/master/fitchoices.md))

***

## Week 6: MWF Sep 26/28/30 + Assigned Lab Times

Reading Week 6: Ivezic 5.5, **5.6, 5.6.1,** _5.6.2-5.6.7,_ 5.7.\*, **5.8, 5.8.1-5.8.3,** 5.8.4-5.8.5, _5.8.6,_ **5.9**, _browse all sections of Chapters 6-9_

Class Week 6:
* Review project criteria and proprietary data guidelines
* Step through sample project (PCA analysis of spectra)
* Discuss potential team projects and available data
* Go over labs completed in prior weeks (bootstrapping, model fitting, fitting choices)
* [Basic Stats IV: Cross Validation](https://github.com/galastrostats/general/blob/master/BasicStatsIV.pdf)

Computer Lab Week 6:
* Tutorials ([Histograms, KDE, and Hypothesis Tests for Comparing Distributions](https://github.com/galastrostats/general/blob/master/distributions.md); [Cross-Validation](https://github.com/galastrostats/general/blob/master/crossvalidation.md))

***

## Weeks 7-14 Overview

Reading for Weeks 7-14:
* as needed for team project
* VoxCharta abstracts and voting, each student one day per week

Class pattern for Weeks 7-14:
* 1-2.5 class times for student half-hour presentations (astrophysics articles and computational methods)
* 0.5-1 class time for computational tools and tricks (TT) and/or VoxCharta discussion

Computer Lab for Weeks 7-14: 6 hours per week spent on project at assigned group computer lab times
(in week 7 examine possible projects with team, write up team project plan using form, and get it approved)

***

## Week 7: MWF Oct 3/5/7 + Assigned Lab Times

* MCMC vs. "brute force" Bayesian fitting
* Finish going over PCA sample project and solutions to last week's tutorials on [distributions](https://github.com/galastrostats/general/blob/master/dists1.py) and [cross-validation](https://github.com/galastrostats/general/blob/master/dists2.py)
* M Receive take-home midterm challenge in class
* W Submit take-home midterm challenge (before class by email), TT Topic: using VoxCharta -- [slides](https://github.com/galastrostats/general/blob/master/wk7slides.pdf)
* F Student Presenters: Erin Conn [seaborn](https://github.com/galastrostats/general/blob/master/Seaborn.pdf) and Michael Hoffman [support vector machines](https://github.com/galastrostats/general/blob/master/SVMPresentationHoffman.pdf)

***

## Week 8: MWF Oct 10/12/14 + Assigned Lab Times

* M Student Presenters: Michael Palumbo ([slides](https://github.com/galastrostats/general/blob/master/PalumboStructuralEvolutionofEarly-TypeGalaxies.pdf) on [arXiv:1305.6931](https://arxiv.org/abs/1305.6931)), Patrick O'Brien ([MCMC](https://github.com/galastrostats/general/blob/master/MCMC_presentation_obrien.pdf))
* W Student Presenters: Callie Hood ([slides](https://github.com/galastrostats/general/blob/master/Hood_articlepresentation.pdf) on [arXiv:1609.09090](https://arxiv.org/pdf/1609.09090.pdf)), Kristy Sakano ([basis and polynomial regression](https://github.com/galastrostats/general/blob/master/Polynomial_and_Basis_RegressionSakano.pdf))
* F VoxCharta + TT Topic: [data analysis with pandas](https://github.com/galastrostats/general/blob/master/pandas_tutorial.ipynb)

***

## Week 9: MW Oct 17/19 + Assigned Lab Times

* M Student Presenters: Mark Tierney ([slides](https://github.com/galastrostats/general/blob/master/GasFractionandDepletionTierney.pdf) on [arXiv:1610.03656](https://arxiv.org/pdf/1610.03656.pdf)), Josh Horowitz ([slides](https://github.com/galastrostats/general/blob/master/HorowitzPovicPaper.pdf) on [1607.03915](https://arxiv.org/pdf/1607.03915v1.pdf))
* W Go Over Midterms (Self-Assessment Due Fri Oct 28) + Student Presenter: Chase Hatcher ([decision trees](https://github.com/galastrostats/general/blob/master/Decision_Trees_Hatcher.pdf))
* Jupyter Notebook Review after Wed labs

***

## Week 10: MWF Oct 24/26/28 + Assigned Lab Times

* M Student Presenters: Michael Hoffman ([slides](https://github.com/galastrostats/general/blob/master/BPASSpresentationHoffman.pdf) on [arXiv:1602.03790](https://arxiv.org/pdf/1602.03790v6.pdf)), Stephen Fanale ([clustering techniques](https://github.com/galastrostats/general/blob/master/clustering_fanale.pdf))
* W VoxCharta + Student Presenter: Michael Palumbo ([advanced FFTs](https://github.com/galastrostats/general/blob/master/FFT-Palumbo.pdf))
* F VoxCharta + TT topic: [advanced linux tools](https://github.com/galastrostats/general/blob/master/linuxTT.txt)

***

## Week 11: MWF Oct 31/Nov 2/4 + Assigned Lab Times

* M Student Presenters: Charlie Bonfield ([neural networks](https://github.com/galastrostats/general/blob/master/Bonfield_NeuralNetworks.pdf)), Erin Conn ([slides](https://github.com/galastrostats/general/blob/master/Monoceros_Conn.pdf) on [arXiv:1205.3177] (https://arxiv.org/abs/1205.3177) and [arXiv:1205.3177](https://arxiv.org/abs/1207.2749))
* W Student Presenters: Sten Delos ([correlation functions](https://github.com/galastrostats/general/blob/master/correlation_functions_sten.pdf)), Patrick O'Brien ([slides](https://github.com/galastrostats/general/blob/master/Astro_presentation_obrien.pdf) on [arXiv:1610.06566](https://arxiv.org/abs/1610.06566v1))
* F VoxCharta + Student Presenter: Sheridan Green ([slides](https://github.com/galastrostats/general/blob/master/Astro_SheridanGreen.pdf) on [arXiv:1609.05917](https://arxiv.org/abs/1609.05917) and [arXiv:1610.06183](https://arxiv.org/abs/1610.06183))
* Jupyter Notebook Review after Fri labs

***

## Week 12: MWF Nov 7/9/11 + Assigned Lab Times

* M Student Presenters: Callie Hood ([optimization and evaluation of classifiers](https://github.com/galastrostats/general/blob/master/CHood_Classifiers.pdf)), Lucas Dehart ([swarm intelligence](https://github.com/galastrostats/general/blob/master/SwarmIntelligence-LucasdeHart.pdf))
* W Student Presenters: Kristy Sakano ([slides](https://github.com/galastrostats/general/blob/master/Sakano-SciencePresentation.pdf) on [arXiv:1610.05301](https://arxiv.org/abs/1610.05301)), Mark Tierney ([Bayesian networks](https://github.com/galastrostats/general/blob/master/BayesianNetworks.pdf))
* F VoxCharta + Student Presenter: Gibson Bennett ([slides](https://github.com/galastrostats/general/blob/master/Bennett_QuenchingAGNHostGalaxies.pdf) on [arXiv:1609.00023](https://arxiv.org/abs/1609.00023))

***

## Week 13: MWF Nov 14/16/18 + Assigned Lab Times

* M Student Presenters: Lucas Dehart ([slides](https://github.com/galastrostats/general/blob/master/MetallicityPresentation.pdf) on [arXiv:1610.06578](https://arxiv.org/abs/1610.06578v2)), TT topic: [advanced Jupyter notebook skills](https://github.com/galastrostats/general/blob/master/notebook_tips_tricks.ipynb) (Rohan)
* W Student Presenters: Josh Horowitz ([discriminant analysis](https://github.com/galastrostats/general/blob/master/DiscriminantAnalysis.pdf)), Sheridan Green ([python multi-processing](https://github.com/galastrostats/general/blob/master/PythonMultiprocessing.ipynb))
* F VoxCharta + Student Presenter: Sten Delos ([slides](https://github.com/galastrostats/general/blob/master/3point_sten.pdf) on [arXiv:1603.08924](https://arxiv.org/abs/1603.08924))
* Jupyter Notebook Review after Fri labs

***

## Week 14: M Nov 21 + Assigned Lab Times

* M Student Presenters: Chase Hatcher ([slides](https://github.com/galastrostats/general/blob/master/darknemesis-hothaloes.pdf) on [arXiv:1607.07445](https://arxiv.org/abs/1607.07445)), Gibson Bennett ([integrating other code bases with Python](https://github.com/galastrostats/general/blob/master/OtherCodeBasesWithPython.pdf))
* WF Happy Thanksgiving!

***

## Week 15: MWF Nov 28/30/Dec 2 + Assigned Lab Times + Final Team Presentations Begin

* M Student Presenters: VoxCharta [last one; double length]
* W Student Presenters: Stephen Fanale ([slides](https://github.com/galastrostats/general/blob/master/MassiveUCDs.pdf) on [arXiv:1610.06174](https://arxiv.org/abs/1610.06174)), Charlie Bonfield ([slides](https://github.com/galastrostats/general/blob/master/Bonfield_rSFR_presentation.pdf) on [arXiv:1611.02713](https://arxiv.org/abs/1611.02713))
* F Dec 2 TT Topic: [automating OS and code interactions with pexpect](https://github.com/galastrostats/general/blob/master/pexpect.pdf); Course Evaluation [no staffed lab times on this date or thereafter]

## Week 16: MW Dec 5/7 Final Team Presentations
* M Dec 5 Team Presentations: 3D Shapes, Inclinations
* W Dec 7 (9:30-11) Team Presentations: Correlation Functions, AGN, Binary Stellar Pops
* Final notebooks due on GitHub by midnight Dec 7th; final intrateam evaluations due on Sakai by midnight Dec 8th

## Final Exam: Friday December 16th 8am
