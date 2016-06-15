Welcome to the jubilant-telegram wiki!


You need docker to build this web boiler plate based on KeyStone JS

1. Download Docker 

2. You can build this as an image using 

`docker build -t theupscale/upscale .` in the end there is a dot don't get confused !

after finishing this you are ready to go and use the keystoneJS with --link of mongoDB which means you need to dockerize another mongo instance which acts as DB for your KEYSTONEJS app, basically one docker one APP/INFRA running on it, or one service one docker 

so you need to 

`docker run --name some-mongo -d mongo`

and 

`docker run -d -p 49160:4000 --link mongo:mongo theupscale/upscale`

so basically this way you are going to link another Mongo instance running within a docker 

Thats It

Go to localhost:4000 