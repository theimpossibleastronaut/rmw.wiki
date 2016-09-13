This is one way to test rmw without it operating on your regular Trash folder:

In rmw.h, change DATA_DIR
`#define DATA_DIR "/testing/.config/testrmw"`

Then build it.

Run the rebuilt binary to create that folder.
Then copy '/etc/rmwrc' into it, and rename the newly-placed 'rmwrc' to 'config'.
* If you didn't use 'make install', then instead of copying /etc/rmwrc, use the copy from
the rmw source directory (./etc/rmwrc)

Add a WASTE folder to the top of 'config', such as
WASTE=$HOME/testing/.local/share/Trash.test

Comment out any other WASTE folders.

The current development version will create directories and their parents; however, if you're using the last release,
make the directory manually:
`~: mkdir $HOME/testing/.local/share/Trash.test`

Copy all the files from your regular Trash into the test folder:
```
cd $HOME/testing/.local/share/Trash.test
cp -a $HOME/.local/share/Trash/* .
```
Now run 'ls'. You should see 2 directories: files, info

Now 'cd' back to $HOME/testing

Create some unnecessary files.
`touch {a..z}`
will create 26 empty files, a-z.

`touch {1..10}`
will create 10 empty file, 1-10

You can now use 'rmw' on these files, or copy real files and directories into ~/testing to try it out.

To test the purge feature:
in 'config', set 'purge_after' to 1, and files will start getting purged from Trash.test withing 24 hours after you've rmw'ing them. (A quicker - more advanced method - is to edit the DeletetionDate in a .trashinfo file in the Trash.test/info folder.)