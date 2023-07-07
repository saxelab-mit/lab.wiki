# OSF

## Overview

OSF is a platform that enables collaboration and Open Science. Sharing materials on OSF ensures a reproducible analysis pipeline and gives other researchers the tools to do similar research. Here is a [link](https://osf.io/cwg9e/) to a Saxelab member's OSF project. [Here's](https://osf.io/kyu3f/) another Saxelab member's project.

1. When a member begins a research project in the lab, they should begin a corresponding OSF project folder, shared with Rebecca.
2. As each element of the project is settled, it should be added to the project. 
- For example, when you have finalized the stimuli you will present to participants, add the stimuli (and any necessary descriptions) and presentation code to the OSF project folder. 
- Similarly, when you have a complete data set, add the clean version, along with a data dictionary to OSF right away. Being timely reduces the archeological challenge later. 
3. For more on how to use OSF, see the corresponding section in the [data sharing wiki page](https://github.com/saxelab-mit/lab/wiki/Data-Sharing).
4. Generally, OSF projects should be made public when the resulting paper is published. 

## What to Share

On OSF, members of the lab will share data, code, and stimuli. We currently do not share raw fMRI data on OSF; that's already on OpenNeuro. 
1. Instead, members should share all the analyzed data that's necessary to recreate the figures in your paper (e.g. behavioral, univariate, multivariate data). 
2. Members should also share any code you used that is non-generic (e.g. any custom scripts already in lab folders). 
3. If applicable, share stimuli (pictures, videos, written prompts).
4. Members should add published papers if possible. 
5. Finally, you should create a README file for variable names, descriptions of the data, and explanations of the experimental protocol. See the above links for examples of these.

#### Data

Members are responsible to make your data as clean and readable as possible. The README should refer to each document of data (eg. spreadsheets, graphs, etc.) with explanations. 

#### README

Once again, refer to the Saxelab OSF projects linked above for examples of README's. Generally, it should contain:
1. Link to your OpenNeuro project, if applicable.
2. Link to any other data sharing websites you've used (eg. Databrary), if applicable.
3. Give a complete description of each script used, with references to external packages used. 
4. Completely explain analyses done and the resulting analyzed data.
4. Link to the OSF project (pointing to this one) just so that the README and project are inextricable.



#### General outline of materials per-experiment: 

+ README

<details> 
<summary>metadata/</summary>

+ data dictionary  

+ preprocessing/analysis tutorial

+ data coding explanation / criteria

</details>

<details> 
<summary>data/</summary>

+ analyzed and/or coded data (as CSVs) 

+ raw fNIRS data / preprocessed fNIRS data if applicable

</details>

<details> 
<summary>scripts/</summary>

+ experiment presentation scripts/ 

  + stimuli 

  + condition ordering scripts if applicable 

  + actual presentation scripts

+ data analysis scripts/ 
  
  + preprocessing scripts 

  + statistical analysis scripts


</details>

<details> 
<summary> preregistration/ </summary>

+ description of study 

+ aims 

+ hypotheses 

+ experimental design and procedures 

+ measures and materials  

+ participants/

  + inclusion and exclusion criteria 

  + sample size & power analysis 

+ preprocessing and analysis plan

</details>


## Guides and Best practices 

* use only machine readable file names (no spaces, capital, weird punctuation .. only '_' and '-')
* version control (matching exact file names to inherently create versions, or using "_YYYY-MM-DD" dated files -- no "final" in file title, etc)
* keep seperate the raw v. processed data and make raw data read-only (e.g. as PDF) especially if this is now primary storage 
* add a license for public domain or CC : https://help.osf.io/hc/en-us/articles/360019737854-License-Your-Project
* [OSF's current general pre-registration template](https://docs.google.com/document/d/1DaNmJEtBy04bq1l5OxS4JAscdZEkUGATURWwnBKLYxk/edit?usp=sharing)
**example preregistrations: ** https://osf.io/e6auq/wiki/Example%20Preregistrations/


<details>
<summary>links for more information about good practices: </summary>

https://help.osf.io/hc/en-us/articles/360021390833-Preregistration

https://help.osf.io/hc/en-us/articles/360019931133-Creating-a-data-management-plan-DMP-document
https://help.osf.io/hc/en-us/articles/360019739054-How-to-Make-a-Data-Dictionary

https://help.osf.io/hc/en-us/articles/360019931173-Sharing-data

https://help.osf.io/hc/en-us/articles/360021566914-Preprints


**For a general guide on good data management practices, see this chapter:**
https://langcog.github.io/experimentology/13-management.html#management


**registrations, registered report, and pre-registrations:**

 https://help.osf.io/hc/en-us/articles/1500005273721-Start-a-Registration

 https://help.osf.io/hc/en-us/articles/360019738794-Select-a-Registration-Template

 https://help.osf.io/hc/en-us/articles/360019738834-Create-a-Preregistration

 https://help.osf.io/hc/en-us/articles/360019930913-Submit-a-Registered-Report

 https://www.cos.io/initiatives/prereg

 https://psych-transparency-guide.uni-koeln.de/preregistration.html (this is a more general resource)

</details>

Here are some general guides for how to use OSF, along with FAQs and explanations of other OSF capabilities: https://help.osf.io/hc/en-us. 

