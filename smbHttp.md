
1. user list
2. share list

user 

* uuid
* username # must be legal unix username, must be unique
* password
* shareHome true or false, if  true, homeDirectory must be provided
* shareName (optional) default to user name
* homeDirectory (if shareHome true, must be provided)

share
* shareName (string, validation?)
* shareDirectory
* writelist
* readlist

### Example

```
{
  "version": "1.0",
  "users": [
    {
      "uuid": "uuid", # required
      "username": "string", # required
      "password": "string", # required
      "directory": "pathString", # optional, if provided, share home
      "sharename": "string" # optional, if not provided, home share uses username; if directory not provided, neglect
    }
  ],
  "shares": [
    {
      "name": "string", # required
      "directory": "pathString", # required
      "writelist": [ # required, must be array, empty array accepted, 
        "uuidString"
      ],
      "readlist": [ # the same
        "uuidString"
      ]
    }
  ]
}
```

### Constraints

string validation: uuid, username, pathString, path exist

writelist/readlist contains valid uuid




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