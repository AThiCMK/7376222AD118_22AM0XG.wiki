1. Logging in to Docker.
2. Download the Docker-desktop for Linux-amd64 (Debian package)

![Screenshot from 2024-08-12 12-14-53](https://github.com/user-attachments/assets/18daa6c6-cc7c-4b8a-9417-080ca855b531)

3. Install Debian package with command "sudo apt-get install ./docker-desktop-amd64.deb" 
4. There's a bug in Ubuntu 24.04 (for users having docker cli and docker-desktop on the same Linux machine), Use the following lines as a temporary workaround,

               sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
               systemctl --user restart docker-desktop
5. Now you can open the docker desktop 

![Screenshot from 2024-08-12 12-27-00](https://github.com/user-attachments/assets/fc0df9bb-f125-41aa-a1ac-1bebf01a3e01)

6. Install Visual studio in App Center

![Screenshot from 2024-08-12 12-30-47](https://github.com/user-attachments/assets/1c5bee0a-f885-4546-82e4-68ff84078bda)
