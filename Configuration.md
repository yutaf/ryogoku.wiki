We need `ryogoku.conf` in the git repository root.  
A sample is here.  

```
[prod]
key /path/to/some.pem
user rob
host 128.199.170.128 128.199.244.193
src build/
path /var/www/html
ref master
pre-rsync ./bin/pre-rsync
post-deploy /var/www/html/bin/update.sh && /var/www/html/bin/update.prod.sh
umask 002

[stage]
key /path/to/some.pem
host jimmy@128.199.170.128 jimmy@128.199.244.193
src build/
path /var/www/html
ref develop
pre-rsync ./bin/pre-rsync
post-deploy /var/www/html/bin/update.sh && /var/www/html/bin/update.stage.sh
umask 002
```

Config consists of two levels.  
`env` and `directive`.  

## Env

env is made from a bunch of directives for deployment.  
It is specified like `[prod]` or `[stage]` in the sample above.  
It has to be surrounded with brackets.  

## Directives

### key (optional)

Path to identity file used by `ssh -i`.

```
key /path/to/some.pem
```

### user (optional)

ssh user

### host

There's two way of setting.

1. ip or domain  
 In this case, we must specify `user` directive.  
 
 ```
 user deploy
 host 128.199.170.128 128.199.244.193
 ```
 
 This means deployment to `deploy@128.199.170.128`, `deploy@128.199.244.193`

2. user@host  
 In this case, we don't need `user` directive.
 
 ```
 host deploy@128.199.170.128 john@128.199.244.193
 ```

### src (optional)

directory or file to be rsynced.  
In other words, rsync's `SRC`

### path

Deployment path.

```
path /var/www/html
```

### ref (optional)

When specified, indicated revision files are deployed.  

We can also pass this by command argument.  
Please note that command argument precedes config one.  

Neither specified, it is set to the current branch's `HEAD`.

### umask (optional)

Sets umask before exporting deployment files from git.  
When we use this directive, we remember to add umask directive with same value to all envs.  
Or permissions are going to be random by each files.

### rsync-option (optional)

```
rsync-option -rlpDvcK
```

### rsync-exclude (optional)

This is the argument for rsync's `--exclude-from=`  
If this directive is specified, ryogoku searches for specified file from git repository root.  
If not specified, ryogoku searches default path; `REPOSITORY-ROOT/rsync-exclude`

```
rsync-exclude .deploy/rsync-exclude
```

### pre-rsync (optional)

We can execute commands or scripts to files exported from git before rsync.  
The commands or scripts are executed at the directory root,  
which is relatively as same as the git repository root.  
You can use `&&` operator for multiple commands or scripts.

```
pre-rsync ./bin/pre-rsync && ./bin/pre-rsync.prod
```

### pre-deploy (optional)

executes commands or scripts to the deployment hosts pre rsync.  
They are executed at indicated `path`.  
You can use `&&` operator for multiple commands or scripts.

```
pre-deploy /var/www/myapp.com/foo.sh && /var/www/myapp.com/symlink.sh
```

### post-deploy (optional)

executes commands or scripts to the deployment hosts after rsync.  
They are executed at indicated `path`.  
You can use `&&` operator for multiple commands or scripts.

```
post-deploy /var/www/myapp.com/update.sh && /var/www/myapp.com/update.master.sh
```

### execute_in_current_dir (optional)

When you put valule to this directive like `execute_in_current_dir yes`, whole ryogoku deployment process will be executed in the current directory, not in the temporary cloned directory.  
This directive is equal to `--current` option.  
**NOTICE : This brings destructive changes to your local repository if you execute in local.**  
I think this would be useful when we want to deploy the build sources in ci server.  
