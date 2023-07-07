
This page describes the Saxelab expectations for standard project management and open science guidelines. 

## MINIMUM STANDARDS: 

[Minimum standards for project management](https://github.com/saxelab-mit/lab/wiki/Data-Sharing).

## Project management

Good practice for sharing science starts with a good framework for creating and managing data and code. This chapter in *Experimentology* offers a good overview of data management practices: https://experimentology.io/13-management.html#management.

_Lab comprehensive project management guide (living document)_
https://docs.google.com/document/d/1wHvMKx5jQ-1kY2aw5ijFj61m2LOg6eao5FJCwTRgqkI/edit#

Also see the TIER structure guide for standardized project organization: https://www.projecttier.org/tier-protocol/protocol-4-0/root/

### Guides on where to put stuff: 

#### Data: 
ALL data, raw and analyzed, should be stored on Openmind (see the lab Openmind wiki [here](https://github.mit.edu/Saxelab/lab/wiki/Openmind-overview)). It is also ideal to keep your stimuli and experiment code here, as well as other project materials, all in a singular master project folder. See the [Lab Storage wiki](https://github.mit.edu/Saxelab/lab/wiki/storage-and-computational-resources) for information about available space on Openmind. 

The only other place your raw data should be is OSF or OpenNeuro. You'll have to share the raw data there anyway eventually, and doing this early serves as a good backup. Reference our [Data Sharing Wiki Page](https://github.mit.edu/MGHPCC/OpenMind/wiki/Lab-Specific-Cookbook:-Saxe-Lab:-Data-Sharing) for help.

##### Analyzed Data

For fMRI data, the lab uses the BIDS format for files and folders. [BIDS](https://bids.neuroimaging.io/) is the convention for storage and sharing of fMRI data.

For extracted responses, behavioural and other types of data, please store the final analyzed data as a spreadsheet (e.g. a .CSV file), and be sure to have an accompanying data dictionary, which clearly explains the meaning of every variable name and the process by which it was generated. 

Analyzed data are stored on OpenMind. **The final copy should go on OSF as early as possible.**

#### Participant Information

1. Any document that allows a specific participant to be identified --- especially real names and email addresses --- MUST NOT EVER be on researchers' own computers. Individual laptops are not secure enough, so pose a significant risk of loss of privacy, and could invalidate our COUHES approval for all lab projects. 
2. This should be stored on Openmind, which has a good backup policy. Eventually, an anonymized version of this will go on OSF or OpenNeuro. 

## Prioritize Open Science

At the beginning of new projects, you should review the [lab's open science policies](https://github.mit.edu/Saxelab/lab/wiki/Open-Science-Policies#osf-projects). It is important to prioritize open science from the start of a project. For example, it is a lab standard goal to pre-register your confirmatory studies...

### Creating OSF projects: 

See the OSF wiki: 
https://github.mit.edu/Saxelab/lab/wiki/OSF-templates-and-guidelines 

### Pre-registrations 

1. We aspire to pre-register ALL of our confirmatory research hypotheses. 
2. Note that we also do plenty of exploratory research and analyses, which are thus not pre-registered. See the [OSF wiki](https://github.mit.edu/Saxelab/lab/wiki/OSF-templates-and-guidelines) for links to preregistration templates. 

### Keeping good code

We aspire for all the code we use in our research to be [FAIR](https://www.go-fair.org/fair-principles/): findable, accessible, interoperable and reusable. 

We generate three kinds of code in our research: (i) code for stimulus presentation and experimental protocols, (ii) code for computational models of cognitive phenomena, and (iii) code for statistical analysis of results. 

See our [good coding practices wiki](https://github.mit.edu/Saxelab/lab/wiki/Good-Coding-Practices)

If an individual's code would be more generally useful, other individuals can make and edit their own copies, but eventually, it's best for the lab manager / technical assistant to make one centralized and up to date copy.

### Data Sharing 

1. We aim to share as much as possible of the data we collect so other scientists can use our data to (i) check our conclusions,  (ii) test their own ideas, and (iii) aggregate our data with other sources. 
2. Ideally we always share the processed data that are sufficient to generate the figures in our papers; when possible we also share raw data. 
3. A complete walkthrough of data sharing at the Saxe lab can be found in our [data sharing wiki page](https://github.mit.edu/Saxelab/lab/wiki/Data-Sharing-Cookbook)
4. Raw fMRI data are anonymized and shared on OpenNeuro
5. Analyzed fMRI data and all fNIRS data  are shared on OSF
6. Baby video data are/will hopefully be shared on Databrary

**See the data sharing wiki:** 
https://github.mit.edu/Saxelab/lab/wiki/Data-Sharing-Cookbook 

