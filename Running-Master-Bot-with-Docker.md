### Docker Setup 

#### Installing Docker
I recommend Docker Desktop, but either will work <br>
https://docs.docker.com/engine/install/ 

if you are not using the Desktop version of Docker, you may need to also install the docker compose plugin <br>
https://docs.docker.com/compose/install/

#### Configuring application.yml
Create an [application.yml](https://github.com/freyacodes/lavalink/blob/master/LavalinkServer/application.yml.example) file in the **bot/** folder.<br>
Changes to the example application.yml is not required, but it must be present in **bot/** folder

#### Configuring config.json
Set up your `config.json` as per the [README](https://github.com/galnir/Master-Bot#important) instructions, <br> but change the 
`"lava_host": 0.0.0.0` to `"lava_host": "lavalinkDocker"`

#### Configuring .env
Inside the **bot/** folder, there is a file called `.env.example.docker` make a copy and rename the copy to `.env`. <br>
**Note** if you already have a `.env` that you made previously, recommend you make a backup and use the example.docker. <br>

#### Starting Everything
run `docker compose -f "docker-compose.yml" up -d --build` in the **bot/** folder.<br>
It may take a minute for everything to build but, that is it.
