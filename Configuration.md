## Configuration

We need `ryogoku.conf` in the git repository root.  
It is like this.  

```
[prod]
user rob
host 128.199.170.128 128.199.244.193
src build/
path /var/www/html
ref origin/master
pre-rsync ./bin/pre-rsync
post-deploy /var/www/html/bin/update.sh && /var/www/html/bin/update.prod.sh
umask 002

[stage]
host jimmy@128.199.170.128 jimmy@128.199.244.193
src build/
path /var/www/html
ref origin/develop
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

When specified, indicated revision files are extracted.  
If specified in command line, command line's value precedes config one.  
Neither specified, it is set to `HEAD`.

### umask (optional)

Sets umask before extracting source files.  
If you use this directive, you should add same umask value to all envs in config.  
Or permissions are going to be random by each files.

### rsync-option (optional)

```
rsync-option -rlpDvcK
```

### rsync-exclude (optional)

This is the argument for rsync's `--exclude-from=`  
If this directive is not specified, ryogoku searches default path; `REPOSITORY-ROOT/rsync-exclude`

```
rsync-exclude .deploy/rsync-exclude
```

### pre-rsync (optional)

You can execute commands or scripts to the extracted files before rsync.  
The commands or scripts are executed at the directory root,  
which is relatively as same as the git repository root.  
You can use `&&` operator for multiple commands or scripts.

```
pre-rsync ./bin/pre-rsync
```

### post-deploy (optional)

executes commands or scripts to the deployment hosts after rsync.  
They are executed in indicated `path`.  
You can use `&&` operator for multiple commands or scripts.

```
post-deploy /var/www/myapp.com/update.sh && /var/www/myapp.com/update.master.sh
```

