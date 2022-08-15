### Docker Setup


#### Installing Docker
https://docs.docker.com/engine/install/

if you are not using the Desktop version of Docker, you may need to also install the docker compose plugin

https://docs.docker.com/compose/install/

#### Config
Setup your `config.json` as per the [README](https://github.com/galnir/Master-Bot#important) instructions, but change the 
`"lava_host": 0.0.0.0` to `"lava_host": "lavalinkDocker"`

#### .env 
Inside the "bot/" folder, there is a file called `.env.example.docker` make a copy and rename this to `.env`

**Note** if you already have a `.env` that you made previously, recommend you make a backup and use the example for Docker


#### Starting Everything
run `docker compose -f "docker-compose.yml" up -d --build` in **bot/**.

it may take a minute for everything to build but, that is it.
