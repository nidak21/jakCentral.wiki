****Tools for doing machine learning for text document classification****

Meant to be independent of any particular classification project.

Repo: https://github.com/nidak21/MLtextTools

This is being reorganized, but is based on [MGI-MLtextTools](MGI-MLtextTools)

# How do utils in bin/ get the sampledatalib and sample class?

* Idea is that all these utils are polymorphic for different sample classes as long as they are subclasses of BaseSample (or for trainModel.py, a subclass of ClassifiedSample). The sample class defines the fields of the samples stored in the sample files.
* The class SampleSet does the reading/writing of the sample files, it needs to know what sample class to instantiate to parse or format the samples in a file.
* The #meta line of each sample file defines the sample class to instantiate, but we need to know what sampledatalib (what Python module) to import that contains that sample class definition.
* Currently, a --sampledatalib param is a required command line parameter on all the utils (unless it is MLbaseSample.py, the default). There is also a --sampletype option to specify the sample class if it is not specified in the file.
  * this is kind of a pain
* Possible solutions
  * get the sampledatalib from an env var
    * this could be either a full pathname of the file to import or just the module name to import via the PythonPath
    * could also support an env var for the sampletype
  * include the sampledatalib as a param on the #meta line
    * in this case including the full pathname would be too specific
  * Which of these options takes precedence if multiple are specified? Proposal:
    1. Command line params override everything, both sampledatalib and sampletype (this is diff from now)
       * this could be useful during development if you end up changing file or class names or are trying different class implementations
    1. #meta line values take next precedence
       * do we require a #meta line? YES, why not.
       * Do we handle missing sampledatalib or sampletype from the #meta line? YES, by having command line params. If for some reason the values are not on the #meta line and not in command line params, then just die with an error
    1. (DEFER THIS FOR NOW, I don't see much need for it since most of the time, the values will be gotten from the #meta line) env param takes next precedence if neither of the above are specified
    1. currently Tuning Scripts get sampledatalib and sampletype from tuning.cfg. Could remove the need for these and do the same logic as the other utils. Should log the full pathname of sampledatalib imported in the log files.
