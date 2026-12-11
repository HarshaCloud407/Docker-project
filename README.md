
# Step 1: Update package information
```
sudo apt-get update
```
# Step 2: Remove old Docker packages
```
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
    sudo apt-get remove -y $pkg
done
```
# Step 3: Update package information
```
sudo apt-get update
```

# Step 4: Install dependencies
```
sudo apt-get install -y ca-certificates curl
```
# Step 5: Create APT keyrings directory
```
sudo install -m 0755 -d /etc/apt/keyrings
```
# Step 6: Download Docker GPG key
```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```
# Step 7: Set GPG key permissions
```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
# Step 8: Add official Docker repository
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

# Step 9: Update package information
```
sudo apt-get update
```
# Step 10: Install Docker Engine
```
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
# Step 11: Add ubuntu user to Docker group
```
sudo usermod -aG docker ubuntu
```

# Step 12: Activate Docker group
```
newgrp docker
```
# Step 13: Verify Docker installation
```
docker --version
```
14. Download the SonarQube Docker image

```
docker pull sonarqube:lts-community
```
15. Create and run the SonarQube container

```
sudo docker run -d --name sonar \
  --restart unless-stopped \
  -p 9000:9000 \
  sonarqube:lts-community
```
-----------Docker-Trouble Shooting Commands--------------
1. docker remove images.

```
docker rmi sonarqube:lts-community
```
2. docker stop container.

```
docker stop sonar
```
3. Stop and remove all containers.
```
docker rm -f $(docker ps -aq)
```
4. Remove all Docker images
```
docker rmi -f $(docker images -aq)
```
5. Remove unused Docker volumes
```
docker volume prune -f
```
6. Remove unused Docker networks
```
docker network prune -f
```
7.Delete everything in one command
```
docker system prune -a --volumes
```
Removes all stopped containers, unused networks, all unused images, and unused volumes. Add -f to skip the confirmation prompt.
