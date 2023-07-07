note from kolydic 7/14/2021: this wiki is copied from the MGHPCC/Openmind wiki page: 

### _Lab Specific Cookbook: Saxe Lab: Data Sharing_

# Overview

One of Saxelab's core values is improving the transparency and reproducibility of scientific research. We participate in the _Open Science Reproducibility Project: Psychology_ and in _Many Babies_. We share the stimuli from all of our studies on the [Saxelab website](https://saxelab.mit.edu/), along with results from our widely used [Theory of Mind Localizer task](https://saxelab.mit.edu/use-our-theory-mind-group-maps); and we are increasingly sharing protocols through [OSF](https://osf.io/), and raw fMRI data through [openneuro.org](https://openneuro.org/). 

This page is (hopefully) the hub to find everything you need to know about data, code, and other material sharing for the sake of open, transparent, and reproducible science. 

# MINIMUM STANDARDS for ALL projects

All projects must now be logged in the lab's Project Library Airtable system (internal to lab members). 


### Raw data storage: 
 
Raw data should be stored on Openmind, not on private computers. Project directories can be created on /om3 or /nese. Project directories should have something like the following organization 
 
        - a data folder, containing folders for raw and processed/analyzed data 
              - data includes: data files themselves, AS WELL AS data dictionaries, describing the contents of the data file clearly for each variable. 
        - a stimuli folder, if relevant (can include stimuli files, copies of surveys, and/or scales and questionnaires)
        - a scripts folder, if relevant 
        - a README 
                - this is very important to have for every project directory on Openmind. Please see [this template](https://github.mit.edu/Saxelab/fmri_analysis/blob/master/template_project_dir/README) which describes the information that should be included in READMEs. 
                - for anything stored on alternative remote repositories, such as OSF or Github, etc., please point to them with stable, accessible links in your README. 
 
 
**Most important to keep on OM is a README and either direct pointers to data, or the data itself.** 
 
 
### For completed projects: 
 
it is important to have a clearly documented final version of your data, whatever data is used in conference/paper submissions. If you have this data available in a remote repository like OSF, you should at least have an OM directory with a README pointing to the OSF link. 
 


# Comprehensive lab guide on project management

https://docs.google.com/document/d/1wHvMKx5jQ-1kY2aw5ijFj61m2LOg6eao5FJCwTRgqkI/edit?usp=sharing 

Note: the above document is a working draft


# Getting Consent

See our wiki on [obtaining consent](https://github.mit.edu/Saxelab/lab/wiki/Obtaining-Consent#2-obtaining-consent-to-share-data)


# OSF

OSF is another platform that enables collaboration and Open Science. Sharing materials on OSF ensures a reproducible analysis pipeline and gives other researchers the tools to do similar research. Here is a [link](https://osf.io/cwg9e/) to a Saxelab member's OSF project. [Here's](https://osf.io/kyu3f/) another Saxelab member's project.

See the new [OSF templates and guidelines page](https://github.mit.edu/Saxelab/lab/wiki/OSF-templates-and-guidelines)


# OpenNeuro

**See the [fMRI data sharing wiki](https://github.mit.edu/Saxelab/lab/wiki/fMRI-data-sharing) for details**