Python Snippets

Virtualenv and Virturalenvwrapper

$ sudo pip install virtualenv

$ cd my_project_folder
$ virtualenv venv
$ source venv/bin/activate

$ pip install requests
$ deactivate

$ pip freeze > requirements.txt

$ pip install -r requirements.txt

$ sudo pip install virtualenvwrapper

$ export WORKON_HOME=~/Envs
$ source /usr/local/bin/virtualenvwrapper.sh
$ pip install virtualenvwrapper-win

$ mkvirtualenv venv
$ workon venv
$ mkproject myproject
$ deactivate

$ rmvirtualenv venv

lsvirtualenv
cdvirtualenv
cdsitepackages
lssitepackages