### Docker Installation

I connected to the cyber-studies VPN and then used ssh to log into my proxmox VM at 10.30.62.10. 

I chose to install docker engine by following the steps in docker's install docs, specifically for [installing docker using the apt repository](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).

This meant running the following commands to setup the apt repository:
- `sudo apt update`
- `sudo apt install ca-certificates curl`
- `sudo install -m 0755 -d /etc/apt/keyrings`
- `sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc`
- `sudo chmod a+r /etc/apt/keyrings/docker.asc`
```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```
- `sudo apt update`

Followed by installing the docker packages
- `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

Next I ran `sudo systemctl status docker` to verify the service was running.

![](dockerImg/dockerRunning.png)

Then I ran `sudo docker run hello-world` to verify the installation works.

![](dockerImg/dockerWorld.png)

### Gotify Setup

With docker installed, the application I chose to setup is Gotify. To do this I went to Gotify's documentation at https://gotify.net/docs/install. Following these directions, I first installed gotify with the command `sudo docker run -p 80:80 -v /var/gotify/data:/app/data gotify/server`. This command pulls the default installation image from docker and starts it automatically.

With the installation running, I then navigated to the WebUI of the Gotify application to verify that it was working. The WebUI was being hosted off of port 80, as seen in the previous docker run command, so I accessed it at `http://10.30.62.10`

![](dockerImg/GotifyWeb.png)

I logged in using the default admin credentials of username "admin" with password "admin", and then immediately changed the password for better security.

I was then able to view the WebUI, including any existing users, apps, clients, plugins, and messages.

![](dockerImg/GotifyWebLoggedIn.png)

To verify my Gotify installation works and can actually send notifications I created an application entry for a test application. I did this by going to the "Apps" tab and clicking "Create Application". I created an application with the name "Test" and the description "Test gotify functionality".

![](dockerImg/GotifyTestApp.png)

I then pressed create and was given a token for that application to use, which I saved in a text editor since it can only be seen that once.

![](dockerImg/GotifyTestAppCreated.png)

Next, I opened up a powershell window on my windows desktop, which I was using to connect to the proxmox VM. From the powershell window I used `curl` to push a message to the gotify webserver that was hosted on my proxmox VM.

- `curl.exe "http://10.30.62.10/message" -H "X-Gotify-Key: <gotifyAppKey>" -F "title=Test Message" -F "message=This is a test message" -F "priority=5"`

This successfully sent a test message which the Gotify WebUI received and displayed, validating that it works.

![](dockerImg/GotifyTestSuccess.png)