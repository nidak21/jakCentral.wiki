## High Level
1. Consolidating/organizing files onto my home laptop from Jax laptop and servers
1. Dev environment on my home laptop
   1. Organize repos, separate from MGI, rename things well
      1. bin vs. lib, Install, Tests
   1. Use github for docs, project definition/tracking, etc.
1. MLtextTools
   1. Infrastructure 1
      1. Mechanism to test bin scripts (test dataset in MLtextTools)
      1. Sample File improvements, meta line, finding sampledatalib
      1. Get figtext extraction module, improve num words, paragraph boundary param
   1. New scripts/functionality
      1. summarizeSamples (pivot table)
      1. grepSamples
      1. fix getSamples.py
   1. Evaluate performance of TextTransformations / regex
   1. Mechanism to do unbalanced datasets
   1. Infrastructure 2
      1. test sample read/write from directories


## Lower Level
1. Consolidating/organizing files onto my home laptop from Jax laptop and servers
   1. (mostly done) file organization
   1. (done) bash_profile and other init files
   1. implement a backup mechanism, external drives, etc.
1. Dev environment on my home laptop
   1. bin and lib setup, dev vs. live
   1. Github repositories: organized and named well, detached from MGI repositories
      * basicShell (miscShell?)
      * basicPyUtils (miscPyUtils?)
      * MLtextTools
      * MGIReferences
      * MGILitClassifier
      * MGItoolsOverview?
      * Examples
      * older repositories - get rid of? Rename?
   1. for each repository:
      1. reorganize/rename files to make sense.
      1. bin vs. lib vs. other directories as needed (ModelDev)
      1. Install mechanism
      1. Automated tests, tests directory, RunTests mechanism
      1. dev setup script so can run/test things within a repository w/o Installing?
   1. Try using Github for documentation, issue/project tracking, etc.
      1. Single Wiki? use MD? Single issue list? Try Projects
      1. Import the few MGI wiki pages that I've brought along
   1. basicShell (miscShell)
      1. structure ok? retire old files
      1. Install
      1. Automated tests?
      1. could convert everything to bash?
   1. basicPyLib (miscPyUtils?)
      1. structure ok? lib directory?
      1. Install
      1. Automated tests
   1. MLtextTools
      1. (done) reorg into bin vs. lib
      1. (done) rename libraries
      1. (done) Install
      1. RunTests, rename test directory, review/add tests to libraries (featureTransform, etc.)
      1. mechanism to test bin scripts? Have a test dataset in MLtextTools?
      1. move getPubMed.py to basicShell?
      1. make bin scripts import sampledatalib from env var or from metadata line
      1. make bin scripts get sampleobjtype from metadata line (already do this?)
      1. evaluate/fix issue w/ blank line at end of sample files
      1. simplify sample file reading/writing by requiring metadata line
      1. test sample reading/writing from directories
      1. add preprocessing steps to metadata line
      1. new script: summarizeSamples.py - pivot tables
      2. new script: grepSamples.py
      1. fix output from getSamples.py
      1. Evaluate performance of TextTransformations / regex matches. See if these can be improved.
      1. mechanism to do unbalanced datasets
      1. get figtext extraction, include number of words in paragraphs option (does this belong in MLtextTools?)
         1. automated tests
      1. MLtuning.py 
         1. evaluate grid search mechanism, 
         1. test using k-fold cross validation
         1. output source definition of best pipeline?
         1. test out num_jobs
         1. make writeFeatures output a header line
         1. move random seed stuff to skhelper? Convert to a class?
      1. make Predictions their own class?
      1. Mechanism to look at overfitting, comparing results on training/validation/test sets over time
   1. MLReferences
      1. adjust to MLtextTool name changes/reorg
      1. Install
      1. Tests
      1. use new grepSamples.py and summarizeSamples.py to pull out interesting training sets
      1. get section splitting
      1. what else?
      1. out there:
         1. detect review papers?
         1. detect references
         1. detect spurious paragraph breaks
         1. try clustering papers, see how the jive with curation group selections
   1. MGIlitClassifier
      1. adjust to MLtextTool name changes
      1. Install
      1. Tests
      1. reorg directory names/files (ModelDev, Train)
      1. MGI Relevance:
         1. use new datasets pulled from MLReferences
         1. convert text transformations to new MLtextUtils tools
         1. try different figure text paragraph lengths
         1. try different text transformations developed for GXDsecondary and gxdhtclassifier
      1. Secondary triage
         1. try unbalanced sets:  GXD, tumor
         1. try AP (balanced?)
      1. understand/try word embeddings
      1. try NER. look for tools. try some dictionary approach
1. Update Anaconda version
1. Other
   1. explore github automation, actions, etc.