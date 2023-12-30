For handling files within a remote location an awesome linux command is `sshfs`. However, if you use the default settings and break the connection with your remote session, the bad mount point error may give you a headache! The sshfs command will try to get a connection again, and even if you just do `ls` over a directory containing your mount point

First, it is important to kill the ongoing buggy `sshfs` process. You can get the process ID from invoking:

```bash
ps -ef | grep sshfs
``` 

Then, use 

```bash
kill -9 sshfs_ID
```

where `sshfs_ID` was the number identifier displayed by the `ps` command in the first step. 

Then, a lazy unmount process may help you cope with the sudden killed session. 

sudo umount -l folder


tags: XXX_copy_error_prompts_from_session

./test_remove/ $ ls
ls: cannot open directory '.': Transport endpoint is not connected
./test_remove/ $ 


find: folder’: Transport endpoint is not connected

