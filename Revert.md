Here's sample for reverting to 2 releases before with `revert` command.  

```
$ ryogoku stage revert 2
  ○ reverting 2 deploy(s)
  ○ deploying
  ○ check ssh connection
ssh -T git@192.168.0.140 :
  ○ fetching updates
Fetching origin
  ○ resetting HEAD to 577cda0

...
```

With `list` command, we can check deployment history before revert.  

```
$ ryogoku stage list
29fd0b9 2015-04-22 16:25 yutaf                ● Enable deleting facebook page recored
93fc19d 2015-04-17 13:28 yutaf                ● Cosme

...
```
