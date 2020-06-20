# Git
## Quick Cheatsheet for Git Commands

Bring a Repository that is hosted on GitHub into a Folder on your local Machine.

`git clone https://github.com/USERNAME/REPOSITORY.git`

`git add FILE` Track your Files and Changes in Git

`git commit` Save your Files in Git

`git push` Upload Git-Commits to a remote Repo, like GitHub

`git pull` Download Changes from the remote Repo to your local machine, the opposite of push

## Typischer Workflow

Um einen lokalen Arbeitsordner zu initialisieren:

`git init`

Zur Statusabfrage:

`git status`

Ein lokales Repository besteht aus 3 Instanzen die von Git verwaltet werden
1. Der Arbeitsordner (also der, den man sieht und in dem man neue Dokumente anlegt)
2. Der Index, welcher als Zwischenstufe agiert (Stage)
3. Der HEAD, der auf deinen letzen Commit zeigt.

Um Dateien auf den Index zu setzen (Stage):

* `git add .` Um alle Dateien im Arbeitsordner zu stagen
* `git add DATEI` Um eine DATEI zur Stage hinzuzufügen

Um die Dateien vom Index zum HEAD zu commiten:

`git commit -m 'Beschreibung'`

