# To make starting the Jupyter environment easier

## 1. edit your .jupyter/jupyter_notebook_config.py

### add the following lines, just after the corresponding default line:
```
c.NotebookApp.ip = 'byrd.ldeo.columbia.edu'
c.NotebookApp.open_browser = False
c.NotebookApp.password = <your hashed password>
c.NotebookApp.port = <your port number>
```

### Notes:
* Your port number can be found by 'finger \<username\>'
* Your hashed password can be made by typing the following in python or notebook:
```
from notebook.auth import passwd; passwd()
```

## 2. now you can log onto byrd, start jupyter and then exit:
```
ssh <username>@byrd.ldeo.columbia.edu
source activate pangeo
jupyter lab &
disown
exit
```

## 3. to stop your jupyter lab process (this will only kill processes you own)
```
ssh <username>@byrd.ldeo.columbia.edu
killall jupyter-lab
```
