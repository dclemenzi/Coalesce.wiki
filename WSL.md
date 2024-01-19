On the Xator Laptop I was able to use the internet to get all of the dependencies downloaded on a WSL Ubuntu 20.04 distribution. After that I ran the following command to export it to a tar file:

wsl --export <DistroName> <FileName.tar>
 
After that, I transferred the '.tar' file to my Parson's laptop and ran the following:
wsl --import <DistroName> <InstallLocation> <FileName.tar>
 
When you import a WSL Distribution it logs you in as root, so you can create a user like so:
adduser <UserName>
 
Then give that user sudo privilege's: 
usermod -aG sudo <UserName>
 
 
You then need to default to that user by creating a file on the distribution like so:
vim /etc/wsl.conf
Inside that file you need:
[user]
default=username
 
Exit out of the distribution and terminate it from powershell:
wsl --terminate <DistroName>