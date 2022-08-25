# Docker Setup 

## Installing Docker
I recommend Docker Desktop, but either will work <br>
https://docs.docker.com/engine/install/ 

if you are not using the Desktop version of Docker, you may also need to install the docker compose plugin <br>
https://docs.docker.com/compose/install/


## Configuring .env for Docker
If you haven't created a `.env` yet
**Note** Inside the `./Master-Bot/` folder, there is a file called `docker.` <br>
it is not necessary to change these <br>

#### Starting Everything
run `docker compose --env-file docker.env up -d --build` in the root folder.<br>
It may take a minute for everything to build but, that is it.
