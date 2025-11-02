
create a git repo: `git init -b main`
you also need to configure your identity for git to know. 

**git** `config --global user.name` "Your Name"
**git** `config --global user.email` "your.email@example.com"

You can also set your editor
**git** `config --global core.editor` "vim" %% # or nano, emacs etc %%

## checking status %%
`git status`

### Adding files to staging

```
git add filename.txt
git add .
```

### Branching and Merging 

`git checkout -b feature-branch-name`

%% Listing all branches %%
`git branch`

%% Switching to main branch %%
`git checkout main`

### Typical workflow with Github

```
git init -b main
git add .
git commit -m "Commit message"
gh repo create my-project --public/private --source=. --remote=origin
git push -u origin main
```

### Complete workflow: Fork -> Branch -> Commit -> Merge

#### 1. Fork the project on Github
`gh repo fork reponame`

#### 2. Clone it into your project
`git clone `

#### 3. Create a branch for your feature or work
`git checkout -b branchname`

#### 4. Add your changes
```
git add <file names>
git commit -m 
```

 #### 5. Push your branch to the fork
`git push -u origin branchname`

#### 6. Create a pull request for merge changes
`gh pr create --title "Give it a title" --body "Text for the body"`


#### Clarifications:

1. what's `gh pr create`
2. In forking, whats the concept of `upstream`


