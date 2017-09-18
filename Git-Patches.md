    git checkout <branch>
    git format-patch origin/master --stdout > <branch>.patch
    git am <branch>.patch