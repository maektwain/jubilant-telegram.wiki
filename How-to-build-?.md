Welcome to the jubilant-telegram wiki!


You need docker to build this web boiler plate based on KeyStone JS

1. Download Docker 

2. You can build this as an image using 

`docker build -t theupscale/upscale .` in the end there is a dot don't get confused !

after finishing this you are ready to go and use the keystoneJS with --link of mongoDB

you need to

`docker run -d -p 49160:4000 --link mongo:mongo theupscale/upscale`

so basically this way you are going to link another Mongo instance running within a docker 

Thats It