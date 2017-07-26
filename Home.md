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
#### There are two types of Merge
```
Fast-forward	: updates are available only in one branch only	
Recursive 	: changes we made in both branch, need commit message
```
Its good to use **git pull** command before **git push**. Git will not allow to pull until you push others commit from remote

When you are done with branch you can safely remove it with below command

```
git branch -d <branch_name> //delete the local branch
git push origin :<branchname> //delete the remote branch
```