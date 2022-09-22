Debian 11

### Add manager user

```
adduser [username]
usermod -aG sudo [username]
```

Verify user in sudo group
```
getent group sudo
sudo whoami
```

### Disable root login via ssh

Edit ssh config: `PermitRootLogin no`:
```
sudo vi /etc/ssh/sshd_config
```

Restart ssh:
```
service ssh restart
```

### Update sources

`sudo apt update && sudo apt upgrade -y`

### Install git

```
sudo apt install git -y
git --version
```

### Install docker

```
sudo apt -y install apt-transport-https ca-certificates curl gnupg2 software-properties-common
sudo curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
sudo echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
docker --version
sudo systemctl status docker
```

```
sudo usermod -aG docker mood
getent group docker
su -s mood
docker run hello-world
```

### Install docker-compose

```
sudo curl -s https://api.github.com/repos/docker/compose/releases/latest | grep browser_download_url  | grep docker-compose-linux-x86_64 | cut -d '"' -f 4 | wget -qi -
sudo chmod +x docker-compose-linux-x86_64
sudo mv docker-compose-linux-x86_64 /usr/local/bin/docker-compose
sudo curl -L https://raw.githubusercontent.com/docker/compose/master/contrib/completion/bash/docker-compose -o /etc/bash_completion.d/docker-compose
source /etc/bash_completion.d/docker-compose
```

To test installation, create a basic docker-compose.yml file and run next commands:

```
docker-compose up -d
docker-compose ps
docker-compose stop
docker-compose rm -f
```
