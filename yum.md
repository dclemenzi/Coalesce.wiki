## Expose
Place rpms under

    /var/www/html/rpm

## Create Repo
    createrepo <dir>
    chmod 755 <dir>
    chmod 644 <dir>/*
    

## Clear checksums

    sudo yum clean metadata 
    sudo yum clean all 