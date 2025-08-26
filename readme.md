Clean `rm` and System back-up

This work will take the `rm` command and substitute it with a safe rm command. 
Rather than deleting files (permanently) it sends files to `/tmp/trash`, logs the action, and then provides tools that can clean or restore the files later.

---

Features
**Careful delete (`rm`)****
  Re**places** files/directories with `/tmp/trash`
  Adds a time stamp to prevent overwriting
  Writes original path, trash path and time to the `/tmp/trash/trash.log`
Restore (`restore`), or, in other words, re-enable (which is actually a slight misnomer) is the operation of restoring certain capabilities that have been disabled by a security policy as the result of some action that triggered the policy. It is a direct opposite of disable.

  Recovers the last matching file in trash
  Recreates destination folder when it was missing
  In case an existing file is already present at the destination, the file will be restored to `filename.restore.TIMESTAMP`
Interactive Restore (`restore-i` )

  More modern variants are based on using `fzf` (fuzzy finder) to locate and choose the entries in `trash.log`
**Trash clean up (`trash-clean`)**

  - Removes trashed items that are older then N days (retaining the log)
structured Logs
  Expotring to CSV (`trash.csv`) and JSONL (`trash.jsonl`)

---

Usage With two of the Wizard attempt types, so-called thin clients and fat clients, the network drive is not mounted at all. The network drive is mounted using a remote control service (RCS) on thin clients and fat clients, respectively.

Safe deleting files
```bash
To file test1.txt write: echo \"hello\
mv test1.txt /tmp/trash

# chea_panharith_script_OS_rmsafe
