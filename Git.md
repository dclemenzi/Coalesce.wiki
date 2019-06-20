## Merging

## Patches
   
    git checkout <branch>
    git format-patch origin/master --stdout > <branch>.patch
    git am <branch>.patch

https://git-scm.com/docs/git-format-patch

## Delete Merged Branches

    git branch -r --merged origin/master | grep -v "master" | sed -e 's#/# #' | xargs -n 2 git push -d

