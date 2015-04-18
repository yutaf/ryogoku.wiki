First of all, we move to the git working directory to deploy.  

```
$ cd ~/Dropbox/develop/tools/sample-app/
```

## Config

Checkout the base branch like `develop` (git-flow), `master` (github-flow) or any branch that will be merged into others or folked from because we are going to commit the config files later.  

```
$ git checkout develop
```

After that, we create config files by this command

```
$ ryogoku init
```

Then below lines are outputted to the stdout.

```
  ○ create /Users/yutaf/Dropbox/develop/tools/sample-app/ryogoku.conf
  ○ create /Users/yutaf/Dropbox/develop/tools/sample-app/rsync-exclude
```

We are going to edit these files.  

#### ryogoku.conf

We specify deployment settings by this file.  
The `env` value is false and each `directive` fields are blank at first.  

```
[env]
user 
host 
src 
path 
ref 
rsync-option 
pre-rsync 
post-deploy 
umask 
```

Let's revise or fill in it.  

```
[stage]
user jimmy
host 128.199.170.128 128.199.244.193
src build/
path /var/www/html
ref origin/develop
pre-rsync ./bin/pre-rsync
post-deploy /var/www/html/bin/update.sh && /var/www/html/bin/update.stage.sh
umask 002
```

We specified `env` value as 'stage' and filled in each `directive` fields and removed some unnecessaries.  
Please read [[Configuration]] for further details.  

Then we commit it.  

```
$ git add ryogoku.conf
$ git commit
```

#### rsync-exclude  
`rsync-exclude` file is used as the argument for rsync's `--exclude-from=`.  
You can indicate files excluded from syncing by it.  
If you would like to know more about it, please check rsync's man page or other web pages.  

We need to commit it too.  

```
$ git add rsync-exclude
$ git commit
```

## Deployment

We have completed all the settings at the former part, So let's deploy.  
But remember to checkout the branch you want to deploy before starting if the current branch is not the one.  

```
$ git checkout release
```

And this branch does not have the config files yet if we followed the former part.  
So we need to merge with previous branch or cherry-pick the commits.  

```
$ git merge develop
```

OK, we have really done this time.  
Let's get deployment started.  
Remember we specified `stage` as the env value in the config.  

```
$ ryogoku stage
```

Then the deployment begins.  

## Variations

#### Dry Run

Pass `-n` or `--dry-run` option If you want to see what files are going to be transfered.  

```
$ ryogoku -n stage
```

#### Specify revision

You can pass any git revisions like hash, tag, branch, and reflog.  

```
$ ryogoku prod HEAD^^
```
```
$ ryogoku prod b7ea7b3
```
```
$ ryogoku prod 1.1.2
```
```
$ ryogoku prod origin/develop
```
