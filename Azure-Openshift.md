## Create Resource Group

    az group create --name oebdp --location eastus

## Create Key Vault

    ssh-keygen -f ~/.ssh/id_rsa -t rsa -N ''
    az keyvault create -g oebdp --name oebdp-keyvault --enabled-for-template-deployment true --location eastus
    az keyvault secret set --vault-name oebdp-keyvault --name keysecret --file ~/.ssh/id_rsa
    scope=`az group show --name oebdp --query id`
    az ad sp create-for-rbac --name oebdp --role contributor --scopes $scope

Copy the output of the service principal creation. 

    curl https://raw.githubusercontent.com/microsoft/openshift-origin/release-3.9/azuredeploy.parameters.json > parameters.json

Edit parameters. Deploy cluster
    
    az group deployment create -g oebdp --name oebdp-cluster --template-uri https://raw.githubusercontent.com/microsoft/openshift-origin/release-3.9/azuredeploy.json --parameters ./parameters.json


    
