First of all, we move to the git repository to deploy.  

```
$ cd Dropbox/develop/tools/php-sample/
```

## Config

Checkout the base branch like `develop` (git-flow), `master` (github-flow) or any branch that will be merged into others or folked from because we are going to commit the config files on current branch later.  

```
$ git checkout develop
```

After that, create config files by this command

```
$ ryogoku init
```

Then lines like below are outputted to the stdout.

```
  ○ create /Users/yutaf/Dropbox/develop/tools/php-sample/ryogoku.conf
  ○ create /Users/yutaf/Dropbox/develop/tools/php-sample/rsync-exclude
```

We are going to edit these files.  

#### ryogoku.conf

We are going to set up deployment settings by this file.  
The directive fields are blank at first.  
So we gonna fill in it like below.  

```
[stage]
host jimmy@128.199.170.128 jimmy@128.199.244.193
src build/
path /var/www/html
ref origin/develop
pre-rsync ./bin/pre-rsync
post-deploy /var/www/html/bin/update.sh && /var/www/html/bin/update.stage.sh
umask 002
```

Please read [[Configuration]] for more detail.  

Commit it After finishing filling.  

#### rsync-exclude  
`rsync-exclude` file is used as the argument for rsync's `--exclude-from=`.  
You can indicate files excluded from syncing by it.  
If you would like to know more about it, please check rsync's man page or other web pages.

```
$ git add ryogoku.conf
$ git commit
```

## Deployment
