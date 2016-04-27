### Env in Docker
```
$ docker pull ubuntu:14.04
$ docker run -ti --name samba ubuntun:14.04
$ curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
$ sudo apt-get install -y nodejs
$ npm install nodemon -g           //hot reload nodemon
$ apt-get install libattr1-dev    //xattr.h
$ apt-get install uuid-runtime    //uuidgen
```
### New Image
```
$ sudo docker commit samba ubuntusmb:v1.1
```
### New Container
```
docker run -ti --name samba -p 137-139:137-139 -p 445:445 -p 3005:3005 ubuntusmb:v1.1
```
### Environment
```
docker cp samba.tar.gz samba:/samba
tar zxf samba.tar.gz -C /
docker cp bossanova samba:/samba
cp /samba/bossanova/etc/init.d/sambactl /etc/init.d/
node client.js
nodemon smbexpress.js
```
### Test
```
npm install -g mocha
```