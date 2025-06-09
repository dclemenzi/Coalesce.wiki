## Merging

## Patches
   
    git checkout <branch>
    git format-patch origin/master --stdout > <branch>.patch
    git am <branch>.patch

https://git-scm.com/docs/git-format-patch

## Delete Merged Branches

    git branch -r --merged origin/master | grep -v "master" | sed -e 's#/# #' | xargs -n 2 git push -d
    git branch -r --merged origin/main | grep -v "main" | sed -e 's#/# refs/heads/#' | xargs -n 2 git push -d 

## Copy Repos

    while read p; do
      git clone https://bitbucket.di2e.net/scm/oebdp/${p}.git
      cd ${p}
      git checkout origin/master
      git remote add inc http://dclemenzi@192.168.11.15:7990/scm/oerep/${p}.git
      git push inc HEAD:refs/heads/master
      cd ..
    done < repos

## Fork Repo

    git fetch
    git remote add <remote> <url>
    git branch -r --merged origin/main | grep -v "main" | sed -e 's#/# refs/heads/#' | xargs -n 2 git push -d 
    git push <remote> --tags "refs/remotes/origin/*:refs/heads/*"

## Recover Deleted File

    git log -- <filename>
    git checkout <hash of commit that delete the file>~1 -- <filename>

## Summary of Delete Files

    git log --diff-filter=D --summary

## Add SSH keys
1. `ssh-keygen -t rsa -C <email address> -f ~/.ssh/github`
1. Enter password and repeat password
1. `cat github.pub`
1. https://github.com/settings/keys
1. Click “New SSH key” and copy the content from step 3
1. `vim ~/.ssh/config`
1. Add github.com host as shown below.
1. `eval "$(ssh-agent -s)"'`
1. `ssh-add ~/.ssh/gitlabs`
1. Enter password

#### Host Configuration
    Host github.com
    User <username>
    IdentityFile ~/.ssh/github

## Setup a systemd to execute script with sudo

1. Update systemd service with 

`   ExecStartPre=/usr/bin/sudo /opt/msct/create-vn.sh`

1. Update sudoers in `sudo visudo` by adding NOPASSWD like so: 
   
`   ec2-user                ALL=(ALL)       NOPASSWD: /opt/msct/create-vn.sh`


    