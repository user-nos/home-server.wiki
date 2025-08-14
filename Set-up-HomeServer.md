# Steps & Links
1. First need to install Ubuntu Server LTS version from here: https://ubuntu.com/download/server
     - Remember to **uncheck** `Set up this drive as an LVM group` else it will partition your drive into many partitions.
     - You also need to reverse a static IP address (internal: meaning on your home network and not with your ISP or whatever) for your home server to make accessing it later on much easier (optional). Using this YT video as a reference: https://www.youtube.com/watch?v=IuRWqzfX1ik
2. Once that's done or when going through the installation process, install ***docker*** and ***docker-compose*** or check steps later down where to install docker if it was not installed during installation of ubuntu server.
3. Once installation is completed, you can then SSH into the server by opening a command prompt and typing: <br/>
   ```
   ssh <your-username>@<your-ip-address>
   ```
4. Then, the first thing to do is disabling your sleep, suspend, hibernate functions on the server so it stays always on.
   - From this article: https://linux-tips.us/how-to-disable-sleep-and-hibernation-on-ubuntu-server/, run the commands:
     ```
     sudo systemctl mask sleep.target
     sudo systemctl mask suspend.target
     sudo systemctl mask hibernate.target
     sudo systemctl mask hybrid-sleep.target
     ```
   - For laptops, run this command: <br/>
     ```
     sudo nano /etc/systemd/logind.conf
     ```
     Make sure to have `nano` installed first, it is a text editing application or use something else you are familiar with.<br/>
     Then, uncomment the following lines: `HandleSuspendKey`, `HandleLidSwitch`, `HandleLidSwitchDocked` and change their values to `ignore`. Save the file and exit the file by pressing `Ctrl + X` then `Y` then `Enter`.
   - Need to restart the `systemd` service for the changes to apply using the command: 
     ```
     sudo systemctl restart systemd-logind
     ```
5. Installing docker when the ubuntu server has finished installing:
   - official website: https://docs.docker.com/engine/install/ubuntu/
   - you basically just need to run the commands in the documentation above: <br/>
     ```
     curl -fsSL https://get.docker.com -o get-docker.sh
     sudo sh ./get-docker.sh --dry-run
     ```
   - after docker installation is done, you can run these commands to be able to use docker commands without `sudo`: <br/>
     ```
     sudo usermod -aG docker <your_user>
     ```