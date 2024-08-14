# Prerequisite:
1. Logging in to Docker.
2. Download the Docker-desktop for Linux-amd64 (Debian package)

![Screenshot from 2024-08-12 12-14-53](https://github.com/user-attachments/assets/18daa6c6-cc7c-4b8a-9417-080ca855b531)

3. Install Debian package with command "sudo apt-get install ./docker-desktop-amd64.deb" 
4. There's a bug in Ubuntu 24.04 (for users having docker cli and docker-desktop on the same Linux machine), Use the following lines as a temporary workaround,

               $ sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
               $ systemctl --user restart docker-desktop
5. Now you can open the docker desktop 

![Screenshot from 2024-08-12 12-27-00](https://github.com/user-attachments/assets/fc0df9bb-f125-41aa-a1ac-1bebf01a3e01)

6. Install Visual studio in App Center

![Screenshot from 2024-08-12 12-30-47](https://github.com/user-attachments/assets/1c5bee0a-f885-4546-82e4-68ff84078bda)

7. python is in-build in Ubuntu 

![Screenshot from 2024-08-12 12-45-50](https://github.com/user-attachments/assets/491ee956-3558-4b24-b5b2-a3f59393c9db)

# Docker Commands:

8. check "docker version"

![Screenshot from 2024-08-12 12-47-12](https://github.com/user-attachments/assets/37cfdc85-b5c5-48b3-8c38-182bf851ff9d)

9. Run "docker info"

![Screenshot from 2024-08-12 14-05-20](https://github.com/user-attachments/assets/4081a013-da33-488f-885f-8da317ab43d1)

10. Run "docker help"

![Screenshot from 2024-08-12 14-08-23](https://github.com/user-attachments/assets/2ca40dab-9d4a-42b5-8900-9fd4c32bdeb5)

11. Run "docker login"

![image](https://github.com/user-attachments/assets/cfa83bf5-b6b8-4e94-b609-48d26759cfae)

If you are getting the following error,

![image](https://github.com/user-attachments/assets/c9b8e754-71fd-4b00-aeca-1a73d3b7e7b5)

follow this steps,

                   $ service docker stop
                   $ rm ~/.docker/config.json
                   $ service docker start

12. Run "docker pull nginx"

![image](https://github.com/user-attachments/assets/88869207-87ad-40bb-85d9-0d0c14fe02ab)

13. Run "docker search nginx"

![image](https://github.com/user-attachments/assets/b2f8375c-1ad6-4d44-a428-7483d2a1448c)

14. Run "docker images"

![image](https://github.com/user-attachments/assets/74c45b6b-ca6c-43ea-b189-7dcd3ded76b4)

15. Run "docker run -itd nginx"

-i - interactive

-d - detached

-t - tty - teletypewriter

![image](https://github.com/user-attachments/assets/1214e4e8-23f8-4317-b702-535c3a2601b5)

16. Run "docker ps"

![image](https://github.com/user-attachments/assets/8b1737f3-363a-44d6-9f52-143f05b231b4)

17. Run "docker stop <container_id>" and check the container status with "docker ps -a"
18. Run "docker restart <container_id>" and check the container status with "docker ps -a"
19. Run "docker stop <container_id>", then "docker start <container_id>" and check the container status with "docker ps -a" before running both commands
20. Run "docker rm <container_id>", ensure the container is stopped before using remove command(use "docker stop <container_id>" to stop the container)

![image](https://github.com/user-attachments/assets/4a570da7-f255-4ea9-9a87-887d9e2f3063)

PORT MAPPING:

21. Run "docker run -itd -p 7777:80 nginx"

![image](https://github.com/user-attachments/assets/5cfefe01-8201-4b34-bfe9-7cde95325f2d)

# Docker File and Building Image:

22. create app.py and write the following code in a text editor(like nano, vi)

![image](https://github.com/user-attachments/assets/73f3fd5d-b617-4783-aac5-12543f287791)

23. Run "python app.py"(if you don't have flask, run "pip install flask")

![image](https://github.com/user-attachments/assets/bafc8fbe-2494-4cc6-8000-cf8cbaa6d166)

Output:

![Screenshot from 2024-08-12 15-57-36](https://github.com/user-attachments/assets/1422942e-9573-46ab-8ada-21aea10752df)

![image](https://github.com/user-attachments/assets/313a0235-b6f3-4f2d-b18d-bff1987e7fb3)

Now to reproduce the above results inside Docker

24. Create a Dockerfile (file shouldn't have any extensions)

![image](https://github.com/user-attachments/assets/fd7fb5c5-08ac-469e-9c65-fc8621c39424)

25. Run "docker build -t <username>/flask-hello-world .

![image](https://github.com/user-attachments/assets/ea285a3d-58b9-4707-a01c-5b452881c9a8)

26. Run "docker run -itd athicmk/flask-hello-world"

![image](https://github.com/user-attachments/assets/ac1f2857-97d4-4ba3-a8da-4aee6fbdc248)

Output:

![image](https://github.com/user-attachments/assets/18c52bf9-31e9-40d1-8674-c7192a26f3b7)

![image](https://github.com/user-attachments/assets/1e9dcb6e-514c-4e3f-a49e-cc413047e476)

27. Run "docker inspect <container_id or image_name>

![image](https://github.com/user-attachments/assets/080d6471-d5fe-437b-85e6-2bfd2095972c)

28. Run "docker save -o file_name.tar <image_name>

![Screenshot from 2024-08-13 09-45-16](https://github.com/user-attachments/assets/87f815af-6c82-4eaa-9ca9-7f3de75e0dc1)

![image](https://github.com/user-attachments/assets/45571fa4-85f4-43bf-8239-1a2d9164ea1e)

29. Run "docker load -i file_name.tar"

![image](https://github.com/user-attachments/assets/d8de48fd-7d05-459b-8302-0660ddeaca8d)

30. Publish your docker image with "docker push <image_name>

![image](https://github.com/user-attachments/assets/725b7109-5dba-4876-8602-122caf71bc7d)

31. Pull your friend's docker and verify their output:

![image](https://github.com/user-attachments/assets/cd5cb4f4-257d-4406-9b98-f78afe7b588e)

![image](https://github.com/user-attachments/assets/32429b08-536a-475e-bde7-5262e0eea0ed)

![image](https://github.com/user-attachments/assets/63fe7f1c-97a7-48a0-90c2-efd1c8d3ce7e)

# Docker Compose:

32. run "docker compose version"

![image](https://github.com/user-attachments/assets/b71348d3-d0be-4c64-bb34-8f2e0907fdec)

33. write a compose.yml/compose.yaml

![image](https://github.com/user-attachments/assets/5e6c7658-e3fa-426d-a91c-b8cfe4fa372d)

34. run "docker compose up -d"

![Screenshot from 2024-08-13 14-36-39](https://github.com/user-attachments/assets/96db1eed-0bc2-4779-9dd7-f3046907e243)

35. run "docker compose stop"

![Screenshot from 2024-08-13 14-57-41](https://github.com/user-attachments/assets/5d77c1c6-d46f-4bb3-916e-1c3cad38e2c1)

36. run "docker compose ps"(to see the list of running containers) and

    run "docker compose restart"

![image](https://github.com/user-attachments/assets/53f8372b-6580-4db9-8433-1cebf223082b)

37. run "docker compose logs" (to view your logs)

![image](https://github.com/user-attachments/assets/a5d190f8-924a-41e4-b44c-1c2c9dea35e8)

38. run "docker compose down" (to shut down all containers running by docker compose)

![image](https://github.com/user-attachments/assets/66453f9d-0af6-44a7-a79e-f4bdc5288156)


# Deploying ML applications as a Container:

39. Write the source code of the application

![Screenshot from 2024-08-14 10-19-55](https://github.com/user-attachments/assets/e0dd85b0-7d32-47f1-a59d-d1d35430650e) 

40. Write the Docker File for your ML application

![Screenshot from 2024-08-13 15-44-27](https://github.com/user-attachments/assets/71409545-7a79-42d6-9959-900d7324094b)

41. Run "docker build -t <image_name> <path_to_Dockerfile>"

![image](https://github.com/user-attachments/assets/61f8cbc9-c814-473d-bb89-a28f8dda7047)

42. Run "docker run -it <image_nmae>" (Pass other necessary arguments, if any required.)

![Screenshot from 2024-08-13 15-51-23](https://github.com/user-attachments/assets/80560a29-8501-4e79-a8b9-6d5ff67449ea)

43. Run "docker push <image_name>" (if you are not logged in, Run "docker login")

![image](https://github.com/user-attachments/assets/2d29f7e2-0f73-4091-979c-c93570e03e3b)
