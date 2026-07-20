# gitlab2
csf_neueda


hi from vat..



lab2 :

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2
$ git clone https://github.com/v2722/gitlab2.git
Cloning into 'gitlab2'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2
$ git status
fatal: not a git repository (or any of the parent directories): .git

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2
$ cd gitlab2

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git add .

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   README.md


Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git commit -m "update to readme"
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'Administrator@EC2AMAZ-64EBKCO.(none)')

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ ^C

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git config --global user.name "Vatsala"

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git config --global user.email "shahvatsala2204@gmail.com"

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git commit -m "update to readme"
[main d454968] update to readme
 1 file changed, 3 insertions(+)

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), 283 bytes | 283.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/v2722/gitlab2.git
   9a743cf..d454968  main -> main

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git pull
Already up to date.

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$ git log
commit d454968b4694cc587972c09114a385410ed16dd3 (HEAD -> main, origin/main, origin/HEAD)
Author: Vatsala <shahvatsala2204@gmail.com>
Date:   Mon Jul 20 06:46:22 2026 +0000

    update to readme

commit 9a743cf92d20a494b75bf22ea926c4b6c2a76b26
Author: Vatsala Shah <142294146+v2722@users.noreply.github.com>
Date:   Mon Jul 20 06:37:09 2026 +0000

    Initial commit

Administrator@EC2AMAZ-64EBKCO MINGW64 /c/csf_neueda_gitlab2/gitlab2 (main)
$
