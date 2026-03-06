# sample-repo
Git練習用

# clone

```bash
daichi@ubuntu:git-course$ git config --list
user.name=Daichi Suzuki
user.email=genshiroku@gmail.com
init.defaultbranch=main
daichi@ubuntu:git-course$ git config --global --list
user.name=Daichi Suzuki
user.email=genshiroku@gmail.com
init.defaultbranch=main
daichi@ubuntu:git-course$ git config --local --list
fatal: --local can only be used inside a git repository
daichi@ubuntu:git-course$ 
daichi@ubuntu:git-course$ cat ~/.ssh/config
Host github.com(gitdsuzuki)
 HostName github.com:gitdsuzuki
 IdentityFile ~/.ssh/id_rsa

Host github.com(d-suzuki-apc)
 HostName github.com:d-suzuki-apc
 IdentityFile ~/.ssh/auto_g.pem
daichi@ubuntu:git-course$ git clone git@github.com:gitdsuzuki/sample-repo.git
Cloning into 'sample-repo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.
daichi@ubuntu:git-course$ 
daichi@ubuntu:git-course$ cd sample-repo/
daichi@ubuntu:sample-repo$ ls -la
total 16
drwxrwxr-x 3 daichi daichi 4096 Mar  6 09:20 .
drwxrwxr-x 3 daichi daichi 4096 Mar  6 09:20 ..
drwxrwxr-x 9 daichi daichi 4096 Mar  6 09:21 .git
-rw-rw-r-- 1 daichi daichi  984 Mar  6 09:20 README.md
daichi@ubuntu:sample-repo$ 
daichi@ubuntu:sample-repo$ git config --local --list
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
remote.origin.url=git@github.com:gitdsuzuki/sample-repo.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main
branch.main.vscode-merge-base=origin/main
daichi@ubuntu:sample-repo$ 
daichi@ubuntu:sample-repo$ git remote -v
origin  git@github.com:gitdsuzuki/sample-repo.git (fetch)
origin  git@github.com:gitdsuzuki/sample-repo.git (push)
daichi@ubuntu:sample-repo$ 
```

# branch

```bash
daichi@ubuntu:sample-repo$ git branch
* main
daichi@ubuntu:sample-repo$ git branch update-readme
daichi@ubuntu:sample-repo$ git branch
* main
  update-readme
daichi@ubuntu:sample-repo$ git checkout update-readme
M       README.md
Switched to branch 'update-readme'
daichi@ubuntu:sample-repo$ git branch
  main
* update-readme
daichi@ubuntu:sample-repo$

$ git checkout -b new-branch
```

# Stage

```bash
daichi@ubuntu:sample-repo$ git status
On branch update-readme
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
daichi@ubuntu:sample-repo$
daichi@ubuntu:sample-repo$ touch README2.md
daichi@ubuntu:sample-repo$ echo "更新" > README2.md
daichi@ubuntu:sample-repo$ git status
On branch update-readme
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README2.md

no changes added to commit (use "git add" and/or "git commit -a")
daichi@ubuntu:sample-repo$
daichi@ubuntu:sample-repo$ git add README2.md
daichi@ubuntu:sample-repo$ git status
On branch update-readme
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README2.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

daichi@ubuntu:sample-repo$

$ git add .

```

# commit

```sh

```