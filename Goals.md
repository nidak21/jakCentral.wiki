## Detailed Goals for Setting Up My Home Dev Env and MGI Literature Classification Tools Clean-up and Further Research
1. Home Laptop
   1. (mostly done) Consolidating/organizing files onto my home laptop from Jax laptop and servers
      1. backup mechanism
   1. Dev environment
      1. Organize repos, separate from MGI, rename things well
         1. bin vs. lib, Install, Tests
         1. combine basicShell, basicPyLib, Examples --> miscUtils (bin/ dotfiles/ lib/python/)
         1. get rid of old repos?
      1. Use github for docs, project definition/tracking, etc. Import MGI wiki pages
1. Major Functional Goals:
   1. Get MGIlitClassifier repo to work in the new environment w/ papers from MGIReferences
   1. Evaluate speed of TextTransformations / regex - how to make it faster?
   1. Update Anaconda version
   1. Mechanism to do unbalanced datasets
   1. Evaluate different text transformation effects on MGIlitClassifier - how much do they help?
   1. Mechanism to look at overfitting, comparing results on training/validation/test sets over time
   1. Understand/try word embeddings
   1. Try NER. look for tools. try some dictionary approach
1. MLtextTools
   1. Infrastructure 1
      1. Mechanism to test bin scripts (test dataset in MLtextTools)
      1. RunTests script, improve lib tests (FeatureTransform, etc.)
      1. Import sampledatalib from meta line or env
      1. Get figtext extraction module, improve num words, paragraph boundary param
      1. Sample File improvements (eol at eof), require meta line, meta line preprocessor steps, 
      1. test out num_jobs in MLtuning.py
   1. New scripts/functionality - want these to help with MGIReferences
      1. summarizeSamples (pivot table)
      1. grepSamples
      1. fix getSamples.py
   1. Infrastructure 2
      1. test sample read/write from directories
      1. MLtuning.py
         1. evaluate grid search mechanism, 
         1. test using k-fold cross validation
         1. output source definition of best pipeline?
         1. make writeFeatures output a header line
         1. move random seed stuff to skhelper? Convert to a class?
      1. make Predictions their own class?
1. MGIreferences
   1. adjust to MLtextTool name changes/reorg, Install, Tests, ...
   1. use new grepSamples.py and summarizeSamples.py to pull out interesting training sets
   1. get section splitting code
   1. Research Ideas:
      1. try clustering papers, see how the jive with curation group selections
      1. detect spurious paragraph breaks
      1. detect review papers
      1. detect text that is a reference
1. MGIlitClassifier
   1. adjust to MLtextTool name changes, Install, Tests, reorg dir names
   1. MGI Relevance:
      1. use new datasets pulled from MGIreferences
      1. convert text transformations to new MLtextUtils tools
      1. try different figure text paragraph lengths
      1. try different text transformations developed for GXDsecondary and gxdhtclassifier
   1. Secondary triage
      1. try unbalanced sets:  GXD, tumor
      1. try AP (balanced?)
1. Other
   1. explore github automation, actions, etc.