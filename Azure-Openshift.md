## Create Resource Group

    az group create --name oebdp --location eastus

## Create Key Vault

    ssh-keygen -f ~/.ssh/id_rsa -t rsa -N ''
    az keyvault create -g oebdp --name oebdp-keyvault --enabled-for-template-deployment true --location eastus
    az keyvault secret set --vault-name oebdp-keyvault --name keysecret --file ~/.ssh/id_rsa
    scope=`az group show --name oebdp --query id`
    az ad sp create-for-rbac --name oebdp --role contributor --scopes $scope

Copy the output of the service principal creation. 

## Deploy Resources

    curl https://raw.githubusercontent.com/microsoft/openshift-origin/release-3.9/azuredeploy.parameters.json > parameters.json

Edit parameters. 

### List Available VM Sizes    
    az vm list-sizes --location eastus | less

Deploy cluster
    
    az group deployment create -g oebdp --name oebdp-cluster --template-uri https://raw.githubusercontent.com/microsoft/openshift-origin/release-3.9/azuredeploy.json --parameters ./parameters.json

Reset ssh keys for each VM

## Install Openshift Yum Repo

    wget -O /etc/yum.repos.d/CentOS-ANSIBLE.repo https://raw.githubusercontent.com/dclemenzi/Coalesce/master/etc/yum.repos.d/CentOS-ANSIBLE.repo
    wget -O /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-ConfigManagement https://raw.githubusercontent.com/dclemenzi/Coalesce/master/etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-ConfigManagement

## Install Openshift

    ssh azureuser@<IP>
    sudo yum -y install centos-release-openshift-origin
    sudo yum -y install openshift-ansible-3.9.0-0.53.0.git.1.af49d87.el7 docker

## Start Docker

    sudo sed -i -e "s#^OPTIONS='--selinux-enabled'#OPTIONS='--selinux-enabled --insecure-registry 172.30.0.0/16'#" /etc/sysconfig/docker
    sudo systemctl enable docker-cleanup
    sudo systemctl enable docker
    sudo systemctl start docker

## Run Playbooks

    sudo wget -O /etc/ansible/hosts https://raw.githubusercontent.com/linuxacademy/content-openshift-origin-azure/master/Inventory.txt
    sudo chmod -R 777 /usr/share/ansible/openshift-ansible/playbooks/
    cd /usr/share/ansible/openshift-ansible/playbooks
    ansible-playbook prerequisites.yml
    ansible-playbook deploy_cluster.yml
