### Docker Installation
You can check [Docker Community Edition](https://docs.docker.com/install/linux/docker-ce/debian/) install guide.
The fast lane commands follow:

Install pre-requisites
```
sudo apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
```
Add Docker Repository
```
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"
```
Install latest Docker CE
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
Verify that Docker CE is correctly installed. Run hello-world image
```
sudo docker run hello-world
```
