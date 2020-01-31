## goal for the week: find the control data from metadata.csv
take metadata.csv and make design file for experiment (for only one TF first)

### questions!
how to count rows then take all but the header?
how do I avoid absolute file paths?

## 01.27.2020 class notes: git
version control system - coordinates work across collaborators
snapshots of project over time
git only adds - don't add data/binary files to your repository (because it can't come off?)
3 states of git: (in order) 
1. modified
2. staged
3. committed -> onto repository

what is a commit?
stored as a 'blob', named as the checksum, with the author's name and a pointer to the tree
each new commit refers back to the commit it came from (**linked list**)

**branches**
allows changes in parallel
the arrows are confusing bc they point to the commit it came from

git is not a backup: all the data is saved in the same directory in which I'm working

remotes: everything happens locally but then can be pushed to remote so people can share

### basic git commands
`git init` creates local repo

`git add <file>` adds file to staging area

`git status`

`git commit` commits changes to repo, add `-m <why message>` to avoid weird error

`git push` pushes to remote

`git pull` pull from remote

`git clone` makes copy from remote

## 01.31.2020 class notes - fiji and stuff.
* I connect to fiji1 or fiji2 (randomly), which goes to a node, each node = 64 CPUS.
* each CPU can run a thread, and pipe stuff back and forth to scratch 
* store final stuff in my home directory, and git clone from scratch
* ` cd ..` x 4 times
* `Users/<id>`
* `cd scratch` -> `ls` -> `Shares Users`

### branches so I don't screw up everything
make a new branch ` git checkout -b soraya_branch`

push that to git `git push -u origin soraya_branch`

move back to master: `git checkout master`
