# Gitolite

Gitolite is a smart git permissions management system built on top of git. We'll use it to manage privacy settings and permissions across user's repositories (and potentially branches).

## The setup

Gitolite runs on gitsubmit.com from the `git` user. Bare repos live in the `/home/git/repositories` directory, however, we never need to use this. Instead, the "living" version (the editable one) lives in `/home/git/repo_management`. If ever working on gitolite administration, this is the directory used. However, please do not make manual edits to the setup; it is not clear how that would interact with pyolite.

## Usage

Gitolite is usually managed manually via a filesystem tracked in a git repository (`gitolite-admin`). However, since we are using it in an automated system, this is not feasible. We'll use pyolite to manage the gitolite administration programmatically. Pyolite handles everything abstract on the git side of things, so all you need to learn is how to use the Pyolite repo / user API in python.