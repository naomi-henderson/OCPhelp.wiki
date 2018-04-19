1. explore your own environment:
```
    echo $SHELL # needs to be /bin/bash (or change shell using 'bash -l')
    echo $HOME  # this tells you your HOME directory
    which python
    python # start python, type some arithmetic (e.g., 2+4) and quit python
```
3. install miniconda, using [appropriate installer](https://conda.io/miniconda.html)
NOTE: save the script, 'Miniconda3-latest-*.sh' to your HOME directory

```   
    cd ~ .                                 # go to your home directory 
    sh Miniconda3-latest-MacOSX-x86_64.sh  # (use Esc or Tab to complete filename)
    source ~/.bash_profile                 # because installation changed our bash settings
    conda update -n base conda             # might have changed since install script downloaded
```
4. set up your notebook environment: (see [Managing Environments](https://conda.io/docs/user-guide/tasks/manage-environments.html))
```
    scp username@byrd.ldeo.columbia.edu:pangeo_environment.yml   ~  
    # edit the pangeo_environment.yml file to add xgcm
    conda env create -f pangeo_environment.yml  # creates environment from file
```
5. set up notebook server: (see [Managing Packages](https://conda.io/docs/user-guide/tasks/manage-pkgs.html) for more information. Chiara says "my general comment whenever you look at this help is: 1) if you like this sort of thing, read through the whole thing. 2) if you feel intimidated by it, just use the links to the topic you care about and focus on that specific step."
```
    source activate pangeo          
    jupyter lab --generate-config  # creates a file called .jupyter/jupyter_notebook_config.py
```   
6.  test your jupyter notebook inserting your port number for the 'xxxx':
```     
    jupyter lab --no-browser --ip=byrd.ldeo.columbia.edu --port xxxx
  # cut and paste link into browser (it is long because this uses a "token" for logging in)
  # hint:  you can edit your .jupyter/jupyter_notebook_config.py to make these options 
  #          permanent and so that you can use a password instead of a token
```
7.  get ready for our first lesson: 
```
  # open a terminal in JupyterLab
      mkdir notebooks
      cp /home/pangeo/notebooks/01*.ipynb notebooks
  # open a new notebook, rename to 'project.ipynb', begin to document your own project

```
8.  If your JupyterLab stops, you can log onto byrd and restart:
```
  ssh username@byrd.ldeo.columbia.edu
  killall jupyter-lab   # in order to stop your prior jupyter lab session
  source activate pangeo
  jupyter lab --no-browser --ip=byrd.ldeo.columbia.edu --port xxxx &
  disown
```
_________________________________________________________

* jupyterlab 'help' has links for JupyterLab, Markdown and Notebooks
* As always [stack overflow](https://stackoverflow.com) is very helpful for specific issues.

* cheat sheets:
     * [unix/linux](https://files.fosswire.com/2007/08/fwunixref.pdf)
     * [conda](https://conda.io/docs/_downloads/conda-cheatsheet.pdf)