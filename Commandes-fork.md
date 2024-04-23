# Fork un repo
Cliquer sur le bouton "Fork"

![image](https://github.com/GhielminiTheo/Labo/assets/143067895/fecfa5af-acfd-4a20-8fff-9bf6e33549ca)



# Clone du fork en local
```bash
[Input]
git clone https://github.com/GhielminiTheo/Labo.git

[Output]
Cloning into 'Labo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```
# Lister les Remote
```bash
[Input]
git remote -v

[Output]
origin  https://github.com/GhielminiTheo/Labo.git (fetch)
origin  https://github.com/GhielminiTheo/Labo.git (push)
```
# Ajout de remote
```bash
[Input]
git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git
```
# Vérification

```bash
[Input]
git remote -v

[Output]
origin  https://github.com/GhielminiTheo/Labo.git (fetch)
origin  https://github.com/GhielminiTheo/Labo.git (push)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (fetch)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (push)

```
# Pull du upstream sur repo local

```bash
[Input]
git pull upstream main

[Output]
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 1.06 KiB | 7.00 KiB/s, done.
From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> upstream/main
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html

```
# Afficher le status
```bash
[Input]
git status
[Output]
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        help.html

nothing added to commit but untracked files present (use "git add" to track)
```
# Ajout du fichier pour la préparation au commit
```bash
[Input]
git add .
```
# Vérification du changement de status
```bash
[Input]
git status

[Output]
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   help.html
```
# Commit du fichier help.html
```bash
[Input]
git commit -m "add help page"

[Output]
[main 2eb0986] add help page
 Committer: Th├®o Ghielmini <theo.ghielmini@eduvaud.ch>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 12 insertions(+)
 create mode 100644 help.html
```
# Vérification du commit
```bash
[Input]
git status

[Output]
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```
# Push du commit sur notre fork
```bash
[Input]
git push

[Output]
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 465 bytes | 465.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/GhielminiTheo/Labo.git
   117f0c1..2eb0986  main -> main
```