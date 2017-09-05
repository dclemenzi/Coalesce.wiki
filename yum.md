## Expose
Place rpms under

    /var/www/html/rpm

## Create Repo
    createrepo .

## Clear checksums

    sudo yum clean metadata 
    sudo yum clean all 