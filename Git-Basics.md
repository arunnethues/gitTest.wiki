### Git Basics
#### Git Work Flow
1. User creates file.
2. Add file to staging area.
3. Commit Changes.

#### Cloning A Repository 
`git clone <url of the remote repository>`

#### To check what’s changed since last commit
`git status`

#### Different ways to add file to staging area

```git add <list of files> :- Add the list of files
git add --all 			:- To add all files 
git add *.txt 			:- Add all txt files in current directory
git add docs/*.txt 		:- Add all txt files in doc directory
git add docs/ 			:- Add all files in doc directory
git add “*.txt” 		:- Add all txt files in whole project
```

#### To commit changes
`git commit -m "commit message"`

#### To view log history
`git log`

#### Discard changes
`git checkout -- <filename>`

#### Undoing a commit

In case we forget to add something on commit

```
git reset --soft HEAD^ //Reset into staging, your changes will be there
git reset --hard HEAD^ //undo last commit and all changes
```

Now you can make changes and recommit

#### Push to the branch
```
git push -u origin master /*
				origin = repository name 
				master = local branch to push
				-u = parameter caching
			  */ 
```

#### Don’t do this after you push to remote server
```
git reset --soft HEAD^ 
git reset --hard HEAD^ 
git reset --hard HEAD^^ 
git commit --amend -m "commit message" 
```

#### Create and switched to the branch 
`git checkout -b <branch_name>`

#### Link Local branch to Remote branch 
`git push origin <branch_name>`

#### Switched to the branch 
`git branch <branch_name> //file available -> only belongs to current branch`

#### Merge branch into master

merge bring one branch changes into another. Follow below command to merge 

```
git checkout master
git merge <branch_name>
```

#### There are two types of Merge
```
Fast-forward	: updates are available only in one branch only	
Recursive 	: changes we made in both branch, need commit message
```
Its good to use **git pull** command before **git push**. Git will not allow to **push** until you **pull** others commit from remote

When you are done with branch you can safely remove it with below command

```
git branch -d <branch_name>   //delete the local branch
git push origin :<branchname> //delete the remote branch
```
#### Understand “git pull” command
1. Fetch(or Sync) our local repository with the remote one.
2. Merge the origin/master with master

Create a new commit for the merge, if local and remote branch contain different comment.

#### Merge conflict

There will be merge conflict, if same file is updated from other user and you are trying to pull

For example: readme.txt file is updated on remote as well as in local comments and you use git pull command to get the content form remote branch then Github will suggest you to edit file manually to fix the conflict on that file

For example file contain : 
```
<<<<<<< HEAD
Our local version
========
Remote Version
>>>>>>>43443434444f44eeesfdss5s555fs5fd5s	
```

use below command after fixing the conflict

`git commit -a`
and github will ask you to add commit after you edit file and fix conflict

#### Rebase

Merge commits are bad, there will be useless extra merge commits, when users are working on same branch

For example comment log  will display “Merge branch 'master' of https://github.com/<repo_link>”

Use below command rather than “git pull” if more than one user are working on same branch

```
git fetch  	 //sync local repository 
git rebase  // move your commit just above commits on remote
```

If you get file conflict issue after run above command, edit file manually to fix the conflict and run below command

`git rebase --continue`

#### Stashing
Temporary save your file when you checkout to the other branch without commit.
 
#### Save modified files and restore last commit
```
git stash save 	// only move track files
git stash save --include-untracked //include all files tracked or non-tracked 
```

`git stash apply 	//bring stashed files back`

Stash is stack, it store the data in stack

#### To view the list of stash

`git stash list`

##### Output
```
stash@{0}: WIP on master: 8e5ec59 commit-when-save
stash@{1}: WIP on master: 8e5ec59 commit-when-save
```

#### To apply particular stash
`git stash apply stash@{1}`

#### Discard stash
`git stash drop`

#### To apply and drop together
`git stash pop`