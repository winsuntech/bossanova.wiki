```
# USER API
```
GET /users
[
  {
    uuid: uuid
    username: string,
    password: string
  },
  {
    ...
  }
]

POST /users
{
  uuid: uuid
  username: string
  password: string
}

return
status 200
status 40?
status 500
```

  username   
  password 
SHARE:
  writelist
  readlist
  enable   //samba是否可用 yes no

ADDSHARE:
  showname   //对外显示名称
  filepath
  guestok
  writable  
  readable  
DELSHARE
  showname
MODSHARE
  showname 
  filepath
  guestok
  writable  
  readable  
```