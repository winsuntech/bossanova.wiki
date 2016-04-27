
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

uuid: uuid validator

username, sharename: all lowercase, [a-z][0-9][:underscore:], must started with [a-z], total length < 32

### Conflict

all username must be unique
all sharename must be unique, including homeshare


```
GET /config

return a previous config or `{}`

POST /config

1. current status: stopped. POST a valid json file start the service
2. current status: started/running. POST a valid json file reload/restart the service
3. current status: started. POST {} json file stop the service
4. current status: stopped. POST {} no action

GET /status

return { status: "Started" | "Stopped" }
```
### Test Example
```
{
  "version": "1.0",
  "users": [
    {
      "uuid": "6256b809-ef22-4885-a333-25d5fc98ff97", 
      "username": "smbtest01", 
      "password": "123456", 
      "directory": "pathString",
      "sharename": "string"
    },
    {
      "uuid": "098c44cb-6550-4709-a3d3-3335bea80bea", 
      "username": "smbtest02", 
      "password": "654321", 
      "directory": "pathString",
      "sharename": "string"
    }
  ],
  "shares": [
    {
      "name": "smbtest",
      "directory": "/home/winsun/share", 
      "writelist": [ 
        "6256b809-ef22-4885-a333-25d5fc98ff97","098c44cb-6550-4709-a3d3-3335bea80bea"
      ],
      "readlist": [ 
         "6256b809-ef22-4885-a333-25d5fc98ff97","098c44cb-6550-4709-a3d3-3335bea80be7"
      ]
    }
  ]
}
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