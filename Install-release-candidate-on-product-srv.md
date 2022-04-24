if the db version is changed:
```
$ cp /opt/flask_tracker/data/tracker.v9.sqlite /opt/flask_tracker/data/tracker.v10.sqlite
```

Execute
```
$  git fetch
$  git checkout --track origin/enhancement/<branch_name>
```

create a new flask conf file from the previous one:
```
alfa@srvclienti:/opt/flask_tracker/conf$  cp flask_conf.py flask_conf.py.9
alfa@srvclienti:/opt/flask_tracker/conf$  nano flask_conf.py
alfa@srvclienti:/opt/flask_tracker/conf$  diff flask_conf.py flask_conf.py.9
26c26
< database_file_ = os.path.join(DATA_PATH, 'tracker.v10.sqlite')
---
> database_file_ = os.path.join(DATA_PATH, 'tracker.v9.sqlite')
```

Install the Release Candidate version and upgrade db (using Flask Migration)
```
alfa@srvclienti:/opt/flask_tracker/PROJECT/flask_tracker$  . ./setenv.sh 
declare -x FT_PROJECT_ROOT="/opt/PROJECTS/flask_tracker"
declare -x FT_RUNCONF_ROOT="/opt/flask_tracker/conf"
declare -x FT_VENV_ROOT="/opt/flask_tracker/venv"
declare -x FLASK_APP="app:_init_app(['/opt/flask_tracker/venv/bin/flask_tracker_run' , '-c', '/opt/flask_tracker/conf/flask_conf.py'])"
alfa@srvclienti:/opt/flask_tracker/PROJECT/flask_tracker$  ft_activate 
(venv) alfa@srvclienti:/opt/flask_tracker/PROJECT/flask_tracker$ pip install -e .

(venv) alfa@srvclienti:/opt/flask_tracker/PROJECT/flask_tracker$   cd src/flask_tracker
(venv) alfa@srvclienti:/opt/flask_tracker/PROJECT/flask_tracker/src/flask_tracker$  flask db upgrade
```
