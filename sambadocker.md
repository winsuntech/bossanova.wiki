###Env in Docker
```
$ docker pull ubuntu:14.04
$ docker run -ti --name samba ubuntun:14.04
$ curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
$ sudo apt-get install -y nodejs
$ npm install nodemon -g
$ apt-get install libattr1-dev
$ apt-get install uuid-runtime
```
###New Image
```
$ sudo docker commit samba ubuntusmb:v1.1
```