Welcome to the gitmks wiki!

CREATING SANDBOX
----------------
To start the Git MKS process, the initial command is to initialize the repository in the
desired file directory.

1. git mks init <Name of desired File Directory>
      - if no folder name is given then the command will just create a .git folder
2. git mks add <PTC_PATH> <Local Directory> <Variant>
3. git br master --track shared/mks
4. git reset HEAD --hard

*** If you need to unstage a commit the correct command to do so is: git reset --soft HEAD^

*** If you need to see the files that are to be pushed after you have committed, the
command to do so is: git diff --stat --cached shared/mks

 git status -s | grep "^??" | awk '{print $2}' | xargs rm                         searches and removes

**** TO UNTRACK FILES: git update-index --assume-unchanged path/to/file
