## Merging

## Patches
   
    git checkout <branch>
    git format-patch origin/master --stdout > <branch>.patch
    git am <branch>.patch

https://git-scm.com/docs/git-format-patch

## Delete Merged Branches

    git branch -r --merged origin/master | grep -v "master" | sed -e 's#/# #' | xargs -n 2 git push -d

## Copy Repos

    while read p; do
      git clone https://bitbucket.di2e.net/scm/oebdp/${p}.git
      cd ${p}
      git checkout origin/master
      git remote add inc http://dclemenzi@192.168.11.15:7990/scm/oerep/${p}.git
      git push inc HEAD:refs/heads/master
      cd ..
    done < repos

## Recover Deleted File

    git log -- <filename>
    git checkout <hash of commit that delete the file>~1 -- <filename>

## Summary of Delete Files

    git log --diff-filter=D --summary
    