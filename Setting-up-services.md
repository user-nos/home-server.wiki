Below will be the services installation procedures for the home server.

# Samba / SMB : Network storage
Following the YT tutorial mentioned above: https://www.youtube.com/watch?v=IuRWqzfX1ik <br/>
- On your server, install the SMB daemon with the following command: <br/>
```
sudo apt install samba
```
- Once that’s completed, you need a directory to store the files you will be sharing on the network. You may choose to create a folder in the `/home/$USER/shared` (replace $USER with your username) directory using the command: <br/>
```
sudo mkdir /home/$USER/shared
```
- Since this folder will likely be accessed by other utilities, like Jellyfin, it is best to give your user all permissions to avoid issues later on using the command: <br/>
```
sudo chown $USER: /home/$USER/shared
```
- Configuring Samba:
  - Edit it with 
```
sudo nano /etc/samba/smb.conf
```
  - Change the line `map to guest = bad user` to `map to guest = never` <br/>
  - Add the folder you just created to the shares by adding these lines at the end of the file:
    ```
    [shared]
       path = /home/$USER/shared
       writeable=yes
       public=no
    ```
  - Save file by pressing Ctrl + X and then Y then Enter
  - Run 
```
sudo smbpasswd -a youruser
``` 
("youruser" needs to be replaced with your username) and set a password for samba
  - Restart Samba with : 
```
sudo systemctl restart smbd
```
  - Next, follow the steps in this guide to setup your shared storage on Windows, Mac: https://chriskalos.notion.site/5d5ff30f9bdd4dfbb9ce68f0d914f1f6?pvs=25. which basically (for windows) is:
    - On your Windows PC, you can right-click This PC in the Explorer, and select Map network drive.
    - Input two backslashes followed by the IP of your server, make sure it’s valid by clicking “Browse” and seeing if your files are in there as they should be.

<br/>
<br/>

# Domain Name + Nginx Proxy Manager / NPM : Setting up domain names instead of remembering ip address and port numbers for each service
 Official github here: https://github.com/NginxProxyManager/nginx-proxy-manager <br/>
 Following the YT tutorial mentioned above: https://www.youtube.com/watch?v=qlcVx-k-02E <br/>
 - Go to www.duckdns.org to create a completely free domain name for your homeserver
 - Next, create the docker-compose file for the NPM container (see docker-compose file in the project)
   - create a docker network first as described in npm documentation so all your docker containers can be put on the same network: ```docker network create npm```
   - see docker-compose file to see how container is put on the network created which is basically add these lines to all other docker-compose files for other services so NPM can find/access/connect to them:
     ```
     networks:
       default:
          external: true
          name: npm
     ```
 - Navigate to the folder where you create the docker-compose.yml file and run it with the command: ```docker-compose up -d```
 - After the NPM container is created, navigate to it by opening its web UI at your-homeserver-ip:81, get the default login credentials on NPM documentation or github
 - Up next, follow up the YT video tutorial to create your SSL certificate and then your first proxy host which is the NPM web UI itself

<br/>
<br/>

# Jellyfin : Media Server/Player
Official doc here: https://jellyfin.org/docs/general/installation/container/ <br/>
Docker Hub page here: https://hub.docker.com/r/linuxserver/jellyfin
- Just create the docker-compose.yml file and where your movies and shows folders will be located and then just run the command: `docker compose up -d` in the folder where the docker-compose.yml file is. (see docker-compose.yml file in repo)
- Then, login into NPM and create another proxy host and point it to the jellyfin container and to the port `8096`
- Access your jellyfin web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Dockge : Docker Management Web UI / Simpler alternative to Portainer
Official webpage here: https://dockge.kuma.pet/
- A sample docker-compose file is found on the official webpage, or you can just check the docker-compose file in this repo
- Simply start the container up with the command `docker compose up -d`
- Then, login into NPM and create another proxy host and point it to the dockge container and to the port `5001`
- Access your dockge web UI on the domain name you created for it in NPM.

<br/>
<br/>

# QBittorrent ~~+ Gluetun (VPN tunnel using free protonvpn)~~
Get docker compose sample for qbittorrent here: https://docs.linuxserver.io/images/docker-qbittorrent/#docker-compose-recommended-click-here-for-more-info <br/>
Get gluetun docker compose sample here: https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/protonvpn.md  <br/>
- Run the docker-compose.yml file in this repo already configured for protonvpn with `docker compose up -d`
- Obviously you need to check the volumes whether you need to create them or change them according to your path
- Also need to put your private_key from protonvpn in the docker-compose file before running it, how to get the key is described in the gluetun-wiki github repo  <br/>  
**Note**: this instance of gluetun + qbittorrent is running on a different machine for me, therefore not using NPM for this one and will just access it via the machine's ip address and port directly.  
**Edit**: Upon using these services, it can be noticed that downloads are not that good when using free vpn given, so unfortunately either you go for a paid vpn that provides good download speed or just torrent without vpn

<br/>
<br/>

# Prowlarr: Torrent Indexer
Get docker compose sample for prowlarr here: https://docs.linuxserver.io/images/docker-prowlarr/ <br/>
[Prowlarr](https://github.com/Prowlarr/Prowlarr) is a indexer manager/proxy built on the popular arr .net/reactjs base stack to integrate with your various PVR apps. Prowlarr supports both Torrent Trackers and Usenet Indexers. It integrates seamlessly with Sonarr, Radarr, Lidarr, and Readarr offering complete management of your indexers with no per app Indexer setup required
- The docker compose is added in the Qbittorrent's docker compose file because they use each other so need to run on the same network, run the docker-compose.yml file in this repo already configured for qbittorrent and prowlarr with `docker compose up -d`
- Obviously you need to check the path whether you need to create them or change them according to your path
- Then, login into NPM and create another proxy host and point it to the machine running prowlarr IP address and to the port `9696`
- Access your prowlarr web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Uptime-Kuma : Services monitoring
Official github page here: https://github.com/louislam/uptime-kuma  
- To deploy Uptime Kuma using Docker Compose, a `docker-compose.yml` file is created to define the service and its configuration. This method simplifies the setup and management of the Uptime Kuma instance.  
- This time around, we are using a Volume for Data Persistence: A Docker volume is created (e.g., uptime-kuma-data) and mounted to the container's data directory (/app/data). This ensures that Uptime Kuma's configuration, database, and logs persist even if the container is recreated or updated.
- The `docker-compose.yml` is available in this repo
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, create the volume, and start the Uptime Kuma container in detached mode.
- Then, login into NPM and create another proxy host and point it to the uptimekuma container and to the port `3001`
- Access your uptimekuma web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Filebrowser : Server File Management Web UI
Official page here: https://filebrowser.org/index.html  
Filebrowser is a self-hosted file managing interface that allows you to manage files and directories through a web interface. It's a simple and convenient way to access, upload, and manage your files remotely.  
- Create a subfolder for 'filebrowser'
- Create a docker compose file for it (available in this repo)
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the Filebrowser container in detached mode.
- Then, login into NPM and create another proxy host and point it to the filebrowser container and to the port `80`
- Access your filebrowser web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Glance : Server Homepage
Official github here: https://github.com/glanceapp/glance  
Configuration documentation here: https://github.com/glanceapp/glance/blob/main/docs/configuration.md  
Glance is basically a homepage you can set up to on your server. It has many widgets, so many that for me, i will be using it as both my server homepage and a landing page that i can point any of my browser to open.  
- Create a subfolder for 'glance'
- Create a docker compose file for it (available in this repo) along with the other folders and files it needs for proper function (folders: assets, config; files: glance.yml, home.yml, user.css; some of these files are optional, it's up to you to decide how you want to structure your files/homepage).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the Glance container in detached mode.
- Then, login into NPM and create another proxy host and point it to the glance container and to the port `8080`
- Access your glance web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Dozzle : Docker Logs Monitoring
Official website: https://dozzle.dev  
Official github: https://github.com/amir20/dozzle  
Dozzle is an open-source project sponsored by Docker OSS. It is a log viewer designed to simplify monitoring and debugging containers.  
- Create a subfolder for 'dozzle'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the Dozzle container in detached mode.
- Then, login into NPM and create another proxy host and point it to the dozzle container and to the port `8080`
- Access your dozzle web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# Watchtower : Docker Containers Updater
Official website: https://containrrr.dev/watchtower/  
With watchtower you can update the running version of your containerized app simply by pushing a new image to the Docker Hub or your own image registry. Watchtower will pull down your new image, gracefully shut down your existing container and restart it with the same options that were used when it was deployed initially.  
- Create a subfolder for 'watchtower'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the watchtower container in detached mode.

<br/>
<br/>

# Beszel : Server Monitoring
Official website: https://beszel.dev/guide/getting-started  
Beszel is a lightweight server monitoring platform that includes Docker statistics, historical data, and alert functions. It has a friendly web interface, simple configuration, and is ready to use out of the box. It supports automatic backup, multi-user, OAuth authentication, and API access.  
- Create a subfolder for 'beszel'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the beszel container in detached mode.
- Then, login into NPM and create another proxy host and point it to the beszel container and to the port `8090`
- Access your beszel web UI on the domain name you created for it in NPM. 
- Then, click on the "Add System" button to input the details for the system you want to monitor and copy the docker-compose for the agent it provides.
- Next up, you need to spin up the docker compose file you copied to start the beszel agent for getting your server stats.

<br/>
<br/>

# Frigate : Local NVR
Official website: https://docs.frigate.video/  
A complete and local NVR designed for Home Assistant with AI object detection. Uses OpenCV and Tensorflow to perform realtime object detection locally for IP cameras.  
- Create a subfolder for 'frigate'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the frigate container in detached mode.
- Then, login into NPM and create another proxy host and point it to the frigate container and to the port `8971` in 'https' mode
- Access your frigate web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# Speedtest-tracker : Internet Speed Tracker
Official page: https://docs.speedtest-tracker.dev/  
Speedtest Tracker is a self-hosted application that monitors the performance and uptime of your internet connection. Build using Laravel and Speedtest CLI from Ookla®, deployable with Docker.  
- Create a subfolder for 'speedtest-tracker'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the speedtest-tracker container in detached mode.
- Then, login into NPM and create another proxy host and point it to the speedtest-tracker container and to the port `443` in 'https' mode
- Access your speedtest-tracker web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# YTPTube : Media Downloader
Official github: https://github.com/arabcoders/ytptube?tab=readme-ov-file  
YT-DLP github: https://github.com/yt-dlp/yt-dlp  
YTPTube is a web-based GUI for [yt-dlp](https://github.com/yt-dlp/yt-dlp), designed to make downloading videos from video platforms easier and user-friendly. It supports downloading playlists, channels, live streams and includes features like scheduling downloads, sending notifications, and built-in video player.  
- Create a subfolder for 'ytptube'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the ytptube container in detached mode.
- Then, login into NPM and create another proxy host and point it to the ytptube container and to the port `8080` in 'http' mode
- Access your ytptube web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# IT-Tools: IT Tools Kit
Official github: https://github.com/CorentinTh/it-tools  
Official site: https://it-tools.tech/  
IT Tools is a utility container providing various information technology tools.  
- Create a subfolder for 'it-tools'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the it-tools container in detached mode.
- Then, login into NPM and create another proxy host and point it to the it-tools container and to the port `80` in 'http' mode
- Access your it-tools web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# Ntfy: Self-hosted Notifications service
Official documentation: https://docs.ntfy.sh/install/  
Official site: https://ntfy.sh/  
Ntfy (pronounced notify) is a simple HTTP-based pub-sub notification service. It allows you to send notifications to your phone or desktop via scripts from any computer, and/or using a REST API. It's infinitely flexible, and 100% free software.  
- Create a subfolder for 'ntfy'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the ntfy container in detached mode.
- Then, login into NPM and create another proxy host and point it to the ntfy container and to the port `80` in 'http' mode
- Access your ntfy web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# Apprise: Centralized Notifications manager/api
Official documentation: https://appriseit.com/api/  
Official github: https://github.com/caronc/apprise-api/  
The Apprise API is a web-based gateway to the Apprise library. It provides a RESTful interface to send notifications, allowing you to centralize your notification configuration and trigger alerts from systems that might not support Python or the CLI directly.  
- Create a subfolder for 'apprise'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the apprise container in detached mode.
- Then, login into NPM and create another proxy host and point it to the apprise container and to the port `8000` in 'http' mode
- Access your apprise web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# Dockmon: Docker Manager
Official github & documentation: https://github.com/darthnorse/dockmon  
Dockmon is a comprehensive Docker container monitoring and management platform with real-time monitoring, intelligent auto-restart, multi-channel alerting, and complete event logging.  
- Create a subfolder for 'dockmon'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the dockmon container in detached mode.
- Then, login into NPM and create another proxy host and point it to the dockmon container and to the port `80` in 'http' mode
- Access your dockmon web UI on the domain name you created for it in NPM. 

<br/>
<br/>

# Termix: SSH Server Manager
Official github: https://github.com/Termix-SSH/Termix  
Official website/documentation: https://docs.termix.site/install  
Termix is an open-source, forever-free, self-hosted all-in-one server management platform. It provides a multi-platform solution for managing your servers and infrastructure through a single, intuitive interface. Termix offers SSH terminal access, SSH tunneling capabilities, remote file management, and many other tools.  
- Create a subfolder for 'termix'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the termix container in detached mode.
- Then, login into NPM and create another proxy host and point it to the termix container and to the port `8080` in 'http' mode
- Access your termix web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Anchor: An offline first, self hostable note taking application
Official github: https://github.com/ZhFahim/anchor  
Anchor is an offline first, self hostable note taking application. Anchor focuses on speed, privacy, simplicity, and reliability across mobile and web. Notes are stored locally, editable offline, and synced across devices when online.  
- Create a subfolder for 'anchor'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the anchor container in detached mode.
- Then, login into NPM and create another proxy host and point it to the anchor container and to the port `3000` in 'http' mode
- Access your anchor web UI on the domain name you created for it in NPM.

<br/>
<br/>

# Immich: Photo and Video Manager
Official github: https://github.com/immich-app/immich  
Official documentation: https://docs.immich.app/overview/quick-start/  
High performance self-hosted photo and video management solution.    
- Create a subfolder for 'immich'
- Create a docker compose file for it (available in this repo).
- Open a terminal or command prompt and navigate to the directory where you saved the docker-compose.yml file. 
- Run the command `docker compose up -d` to download the image, and start the anchor container in detached mode.
- Then, login into NPM and create another proxy host and point it to the immich container and to the port `2283` in 'http' mode
- Access your immich web UI on the domain name you created for it in NPM.

<br/>
<br/>