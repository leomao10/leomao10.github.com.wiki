# Git

Git is a distributed source control management system. 

It is very powerful and very fast.

## First time system setup

Setup user name and email

`git config --global user.name "Your Name"`

`git config --global user.email youremail@example.com`

Setup DiffMerge tools:

`TO BE EDITED`

## Common .gitignore file

```
.bundle
db/*.sqlite3*
log/*.log
*.log
tmp/**/*
tmp/*
doc/api
doc/app
*.swp
*~
.DS_Store
```

## Setup Remote repository in Github

Assumed that you already have a Github account. You could use this command to setup a remote repository:

`git remote add origin git@github.com:#{your account name}/#{project name}.git`
