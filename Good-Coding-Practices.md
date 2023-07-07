
# FAIR coding

FAIR stands for Findability, Accessibility, Interoperability, and Reusability -- it is a set of principles and guidelines to help your coding practices be more shareable and understandable by others -- or by yourself at a later date when your own code may easily confuse you :)

Details here: https://www.go-fair.org/fair-principles/

# Version Control 

Version Control is an essential part of open and reproducible science. Good coding practices for open science include creating and maintaining scripts (stimulus presentation scripts, analysis scripts, etc.) such that they are accessible / sharable, and transparent. Version control entails keeping systematic records of changes to scripts and keeping track of / access to coding environments, software, and package versions. Here are some tools that will help with that: 

## Singularity Containers 

Singularity containers create snapshots of environments scripts are run in, so that all operating systems, software, and packages are kept in a static state. This means that even if software updates in a way that would break your analysis scripts, you can still run the code in the exact same way within a "container." 

See our [wiki page on singularity](https://github.mit.edu/Saxelab/lab/wiki/Singularity) for more information. 


## Git / Github

Please see the git/Github wiki for details! https://github.mit.edu/Saxelab/lab/wiki/git-and-Github 


## Other resources: 

### renv for R

See the [R resources wiki](https://github.mit.edu/Saxelab/lab/wiki/R,-Rstudio,-RMarkdown-resources#version-control-renv) for information about renv, a tool for version control in R 

### VScode 

This is a brief overview of a way to interact with Openmind via Visual Studio (VS) Code. VS Code is a good general-purpose programming IDE, similar to PyCharm or RStudio, except that its use is not restricted to any particular programming language (for an introduction see [here](https://code.visualstudio.com/docs/introvideos/basics)). Here we will focus on how VS Code allows you to interact with remote servers such as openmind. **You do not have to use VS Code for programming in order to benefit from it!** Instead it can just serve as a replacement for interacting with openmind via FastX, sshfs or the terminal.

Everything you can do in VS Code you can do through the terminal, but VS Code has some benefits:

- Easy SSH into common target folders on openmind
- Navigate between folders on openmind in a ‘Finder’ interface
- Transfer files between local and remote folders via drag and drop
- Debug scripts that are on openmind

<summary>Steps to get started:</summary>

<details>

1. Download VS Code and open it. 

2. Open the ‘Extensions’ tab on the left hand side and search ‘ssh’. 

3. Install the ‘Remote - SSH’ extension by Microsoft.
4. Once the installation is finished, two blue arrows should appear on the bottom left. 

5. Click the arrows and select ‘+ Add New SSH host’.

6. Enter your typical ssh command (this is the only time you’ll do this): ssh username@openmind7.mit.edu

7. Select the top config file.

8. A box should pop up saying ‘Host added!’ - press ‘Connect’. Enter your credentials.

9. A new VS Code window will pop up, but now on the bottom it should say ‘SSH: openmind7.mit.edu’. You’re now connected to openmind.

10. On the top left, select ‘Open Folder’ and enter your target directory, e.g. /nese/mit/group/saxelab/users/galraz/ (this is also the only time you’ll do this)

The next time you log in, the paths you navigated to on openmind are available to ssh into directly via the ‘Remote Explorer’ tab on the left (below Extensions). The Remote Explorer lists ‘SSH targets’ which are directories you have ssh’ed into in the past. In general, it is recommended to SSH into the outermost directory that you’ll need, because all the sub-directories will be available to you, but you can’t navigate to the parent folder of the folder you ssh’ed into.

Once you’re in your target directory, you can interact with openmind folders similar to the ‘Finder’ on Mac OS. You can drag files from your local computer into a folder on openmind, and you can get a local copy of a file on openmind by right clicking any file(s) and pressing ‘Download…’.

If you have scripts that you want to run on openmind, you can debug them in VSCode directly. Once you download the extensions you need (e.g. R, Python, MATLAB), you can run and debug scripts using the functionality of VS Code (breakpoints, debug console etc.). 

Just a minor note that when you debug scripts in VS Code, this necessarily occurs on the head node. If running your scripts involve heavy computation, it’s better to do this using a compute node, either in an interactive session in a Jupyter Notebook ([link](https://github.mit.edu/Saxelab/lab/wiki/Jupyter-Notebooks)) or as a job submission using ‘sbatch’.
</details>

Once you are using VSCode, you can do more to improve your experience using VScode with the Openmind cluster. See [part 1](https://www.youtube.com/watch?v=u9k6HikDyqk) and [part 2](https://www.youtube.com/watch?v=CsgBGpampvc) of  a presentation about using VScode on high computing clusters, also linked with more documentation [here](https://github.com/sharcnet/vscode-hpc#vscode-hpc). 