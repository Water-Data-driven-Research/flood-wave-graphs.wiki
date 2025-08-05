# Interpreter for the project

In this project we use `python-3.10.12` based docker interpreter in pycharm. For this purpose there is a Dockerfile in the repository which is responsible for the docker interpreter build process. It takes a while for the machine to build, but due to the better compute isolation via docker, this enhances the local running speeds.

## Installation process
### step 0
- If you have docker installed on your machine, uninstall it with the following commands to make a fresh install:

`sudo apt-get purge -y docker-engine docker docker.io docker-ce docker-ce-cli docker-compose-plugin`

`sudo apt-get autoremove -y --purge docker-engine docker docker.io docker-ce docker-compose-plugin`

and run this afterwards:

`sudo rm -rf /var/lib/docker /etc/docker`

`sudo rm /etc/apparmor.d/docker`

`sudo groupdel docker`

`sudo rm -rf /var/run/docker.sock`

`sudo rm -rf /var/lib/containerd`

`sudo rm -r ~/.docker`

You can check if the docker is uninstalled completely with `systemctl status docker`

It should return something like can't find docker...

Now that your machine is docker free, install it with the following commands:

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sh get-docker.sh`

`curl -fsSL https://test.docker.com -o test-docker.sh`

`sh test-docker.sh`

You can test wether docker is installed properly or not with this command: `sudo docker run hello-world`

If it runs properly, your docker is RTU.(Ready To Use)

You have **only one** step to complete the installition:
- **Add your user to the docker group** with the following command: `sudo usermod -a -G docker USERNAME`

(Without this, PyCharm can't connect to the docker daemon, because the permission to it will be denied)

Restart your machine and your docker is now RTU in PyCharm as well

- Go to `settings` in pycharm
- Select `Docker` under `Build, Execution, Deployment` tab on the left-hand side
- Select `Unix socket` then select `unix:///var/run/docker.soc` (This selects the native docker in your system)
After this, the page should look like this:
![339978139-969edb94-db7c-4d68-82ed-2571e2e64ba3](https://github.com/user-attachments/assets/e2f4144b-36a7-47a9-a720-b2a3c8db8152)


### 1st step
- Go to `settings` -> `Python Interpreter` 
- Open the `Python Interpreter` drop-down list
- Click `Show All...`

If you did it right this page comes up:

![339844854-19a7e1d0-b814-42d9-ad68-45d675647da5](https://github.com/user-attachments/assets/222f508d-4e8e-49ac-86b2-6364587f6ca3)

### 2nd step
- Click to your current interpreter in the list on the left, and delete it with the `-` button.
- Then delete the `venv` folder from the project 
> - You can do this by going to the `home/$username$/PyCharmProjects/ATIVIZIG-development/ovf-adattisztitas` in your file viewer and delete the `venv` folder(we assume developers are using linux)

### 3rd step
- Go back to the PyCharm page shown on the picture above
- Click `+` -> `On Docker...` 
This page shows up:

![339846910-4df70c35-c537-4518-b07c-7f2c4879a62b](https://github.com/user-attachments/assets/22dcf051-f380-40eb-a46a-c81a42f48ed1)

- If the page is set exactly like the picture shows, you are good to go.
> - If not, select `Build` and in the `Dockerfile` field write `Dockerfile` without extension
- Click `Next`

This picture should pop up:

![339848015-2f85fa60-a23e-44f4-ba83-358074052e92](https://github.com/user-attachments/assets/c937a78b-e9ef-44b8-bf8d-7682842a9276)

### 4th step
- Take a nap, or make a fruit bowl, because it's gonna take a while, and you cant do anything in pycharm while this docker image is building.

### 5th step
- Wait for the finish page:
![339854150-76c826fd-f04a-4b35-b723-f79ce895dc33](https://github.com/user-attachments/assets/7ed6f968-75af-4060-ae52-ea08898cd7ea)

- Click `Next` This page shows up:
![339854452-fd2b849f-37ae-4f26-ac3a-69d3b44562d1](https://github.com/user-attachments/assets/cb9a20c2-4114-49f6-8e91-7a3dd024445e)

- Select `System Interpreter`
- Click `Create`

### 6th step
- Take another nap, eat your remainig fruit from the fruit bowl :)

### 7th step
- After finish, check yur interpreter in the bottom left. It should look like this:
![339855923-6209f38e-705d-49f8-accf-46cabeffbbef](https://github.com/user-attachments/assets/25eed740-62aa-4a04-8f7c-a4b41b4967de)

Done :)

# Példa Dockerfile-ra
Dockerfile:

```
# Python image to use.
FROM python:3.10-slim-buster

WORKDIR /app

RUN apt-get update

# Update pip
RUN python -m pip install --upgrade pip

# copy the requirements file used for dependencies
COPY ../../requirements.txt .

# Install any needed packages specified in requirements.txt
RUN pip install -r requirements.txt

# Copy the rest of the working directory contents into the container at /app
COPY ../.. .

# Add path to pythonpath
ENV PYTHONPATH=/app/

# Run build_test.py when the container launches
ENTRYPOINT ["pytest", "ovf_adattisztitas/test/build_test.py"]
```
