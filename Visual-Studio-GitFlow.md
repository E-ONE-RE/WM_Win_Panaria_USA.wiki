Welcome to the Visual Studio GitFlow!

# **GitHub Flow**

## Remote Branch:
### **Shared branch:**
- Master (Production version merged only from test branch in case of a new release)
- Test   (Test version merged only from developer branch)
### **Personal branch:**
- svil-luca (single developer branch)
- svil-marco (single developer branch)
- svil-sandro (single developer branch)

***

## Local Branch:
- svil-luca (Luca's developments) 
- svil-sandro (Sandro's developments) 
- svil-marco (Marco's developments)
- test (created only for testing purpose)
- master (created only for testing purpose)

## **GitFlow rules for push and merge**

### **PUSH** 
### Synchronize changes from local branch to remote branch
- From local developer branch to origin developer branch: Stage all file / comment / commit and push

- From local/svil-sandro    **PUSH**   to origin/svil-sandro
- From local/svil-marco     **PUSH**   to origin/svil-marco
- From local/svil-luca     **PUSH**   to origin/svil-luca

***
### **MERGE** 
### Merge changes from remote branch to remote branch
- Open GitHub web/desktop: create a pull request and merge from origin developer branch to origin/test and then from origin/test to origin/master.

- origin/test (base) **MERGE** From origin/svil-sandro    
- origin/test (base) **MERGE** From origin/svil-marco 
- origin/test (base) **MERGE** From origin/svil-luca

- Resolve conflicts if appens, from GitHub editor (simple conflicts) or GitHube desktop (complex conflicts).
[Resolving conflicts](https://help.github.com/articles/resolving-a-merge-conflict-on-github/)
- After a merge from developer branch to origin/test merge your local developer branch from origin/test and (optional) push to remote developer branch.

In case of new release: 
- origin/master (base) **MERGE** from origin/test

***


## **Restrictions**

- Never push or merge directly from local to origin/test or origin master.
- Merging origin/master ONLY from origin/test and ONLY AFTER having tested positively the origin/test branch.

***
## Guides
- [GitHub on Visual Studio](https://docs.microsoft.com/it-it/vsts/git/tutorial/gitworkflow?view=vsts)