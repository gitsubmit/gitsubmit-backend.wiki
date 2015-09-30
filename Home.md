Welcome to the __GitSubmit__ repo wiki!

Here is where we can track various piece of knowledge.

Check out [git tips and tricks](https://git-scm.com/book/en/v1/Git-Basics-Tips-and-Tricks) for cool stuff (like bash auto-completion, if you're on OSX)

## Repos Structure
There are a couple of repos under the `gitsubmit` organization:
- `gitsubmit/gitsubmit-backend`: this contains all the back end code (mongodb, flask, user git repos, CI, etc.)
- `gitsubmit/gitsubmit.github.io`: this contains all the front end angular code and assets served via Github.
- `gitsubmit/materialize`: for customizing the materialize framework, such as changing the sass modules or primary/secondary colors. This repo is included in `gitsubmit/gitsubmit.github.io` as a submodule.

# Running local instances of servers

## Front

1. clone the frontend repo
1. `cd path/to/frontend/repo` (index.html should be in the cwd)
1. `python -m SimpleHTTPServer`
1. Load localhost:8000 in a browser

## Back (API)

1. (optional) Turn on any virtualenv
1. `pip install -r requirements.txt` # (for gunicorn)
1. `cd /path/to/gitsubmit/src/`
1. `/path/to/my/virtualenv/bin/gunicorn --access-logfile my_local_access.log -w 1 -b :5555 app:app &`

Note: `-w 1` means 1 worker thread. Increase at your own risk. `-b :5555` means the api will be served on port 5555.

# Serve/view the front end on localhost
1. Open a terminal to the root of the `gitsubmit.github.io` folder (you can see `index.html`, `assets`, `README.md` and others)
2. Serve the static files from this folder via a web server.

- If you have Python 2, run:
```
python -m SimpleHTTPServer 
```
then open the browser at `http://localhost:8000`

- If you have Python 3, run:
```
python -m http.server
```
then open the browser at `http://localhost:8000`

(notes:
- the Python version can be found when you launch the interactive `python` in command line or IDLE
- port number can be specified as an argument to the command e.g. `python -m SimpleHTTPServer 9001` or `python3 -m http.server 8005`; default port is 8000)