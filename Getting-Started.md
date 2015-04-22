First of all, we move to the git working directory to deploy.  

```
$ cd ~/Dropbox/develop/tools/sample-app/
```

## Config

Checkout the base branch like `develop` (git-flow), `master` (github-flow) or any branch that will be merged into others or folked from because we are going to commit the config files later.  

```
$ git checkout develop
```

After that, we create config files by `init` command

```
$ ryogoku init
```

Then these lines are outputted to the stdout.

```
  ○ create ryogoku.conf
  ○ create rsync-exclude
```

We are going to edit these files.  

#### ryogoku.conf

We specify deployment settings by this file.  
Please read [[Configuration]] for further details about it.  

At first `env` is supplied temporarily and `directive` fields are blank.  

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

Let's revise and fill in it.  

```
[stage]
user jimmy
host 128.199.170.128 128.199.244.193
src build/
path /var/www/html
ref release
pre-rsync ./bin/pre-rsync
post-deploy /var/www/html/bin/update.sh && /var/www/html/bin/update.stage.sh
umask 002
```

We specified `env` value as **stage**,  
filled in each `directive` fields,  
and removed some unnecessaries.  

Then we commit it.  

```
$ git add ryogoku.conf
$ git commit
```

#### rsync-exclude (optional)  
`rsync-exclude` is a file to indicate excluded files from deployment.  
So, it is unnecessary if we want to deploy all files.  

It is used as the argument for rsync's `--exclude-from=`.  
Please check `rsync` for further detail.  

We edited it as below this time.  

```
.*
src
```

We need to commit it too.  

```
$ git add rsync-exclude
$ git commit
```

## Deployment

We have completed all the settings at the former part, So let's deploy.  
But remember to checkout the branch you want to deploy if the current branch is not the one.  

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
$ ryogoku prod develop
```
