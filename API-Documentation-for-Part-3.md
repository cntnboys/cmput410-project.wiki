Table of Contents
---
1. [Get Specific Post] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p0)
2. [Get All Posts](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p1)
3. [All Posts Visible to Currently Authenticated Author] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p2)
4. [Posts By Author Visible to Currently Authenticated User] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p3)
5. [Get All Authors](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p4)
6. [Friend Request Post](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p5)
7. [Get Post if FOAF](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p6)
8. [Check if anyone in list is a friend](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p7)
9. [Get Friend Status](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p8)
10. [Basic Auth](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p9) 

---

<a name=p0 />
__1. Get a single post:__ Status: ```Online```  

GET to http://thought-bubble.herokuapp.com/main/api/getapost/?postid=5b83757e-3eb1-4326-bf8f-df1d295bbd30

>GET /main/api/getapost/?postid=5b83757e-3eb1-4326-bf8f-df1d295bbd30 HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u <user>:<host>:<password> --request GET 'http://thought-bubble.herokuapp.com/main/api/getapost/?postid=5b83757e-3eb1-4326-bf8f-df1d295bbd30'

__Responds with:__

    {
    "posts": [
        {
            "author": {
                "displayname": "btrinh", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "42567a5b-81b8-4962-a9d7-2b558b9da5c9", 
                "url": "thought-bubble.herokuapp.com/main/btrinh/42567a5b-81b8-4962-a9d7-2b558b9da5c9/"
            }, 
            "comments": "[]", 
            "content": "This is my first public post!", 
            "content-type": "", 
            "description": "", 
            "guid": "5b83757e-3eb1-4326-bf8f-df1d295bbd30", 
            "origin": "thought-bubble.herokuapp.com", 
            "pubdate": "2015-04-04 03:31:36.328004+00:00", 
            "source": "http://thought-bubble.herokuapp.com/main/getapost/?=5b83757e-3eb1-4326-bf8f-df1d295bbd30/", 
            "title": "Hi everyone!", 
            "visibility": "public"
        }
    ]
    }
---
<a name=p1 /> 
__2. Get all posts marked public:__ Status: ```Online```  

GET to http://thought-bubble.herokuapp.com/main/api/getposts/

>GET /main/api/getposts/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u <user>:<host>:<password> --request GET 'http://thought-bubble.herokuapp.com/main/api/getposts/'

__Responds with:__

    "posts": [
        {
            "author": {
                "displayname": "konrad", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "0d35e7a4d97b11e49020005056041008", 
                "url": "thought-bubble.herokuapp.com/main/konrad/0d35e7a4d97b11e49020005056041008/"
            }, 
            "comments": [], 
            "content": "fasdf", 
            "content-type": "", 
            "description": "", 
            "guid": "33b311fed97b11e48356005056041008", 
            "origin": "", 
            "pubdate": "2015-04-03 14:39:10.451755+00:00", 
            "source": "", 
            "title": "asdf", 
            "visibility": "public"
        },  
        {
            "author": {
                "displayname": "btrinh", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "42567a5b-81b8-4962-a9d7-2b558b9da5c9", 
                "url": "thought-bubble.herokuapp.com/main/btrinh/42567a5b-81b8-4962-a9d7-2b558b9da5c9/"
            }, 
            "comments": [], 
            "content": "Weekend shmeekend", 
            "content-type": "", 
            "description": "", 
            "guid": "10f3c573-8c42-44a0-8e7c-c0a1303141ed", 
            "origin": "", 
            "pubdate": "2015-04-04 08:21:18.507777+00:00", 
            "source": "", 
            "title": "Second post", 
            "visibility": "public"
        }
    ]
    }
---
<a name=p2 /> 
__3. Get posts that are visible to the currently authenticated user:__ Status: ```Online```  

GET to http://thought-bubble.herokuapp.com/main/api/author/posts2/

>GET /main/api/author/posts2/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json
    
    curl -u <user>:<host>:<password> --request GET 'http://thought-bubble.herokuapp.com/main/api/author/posts2/'

__Responds with:__

    "posts": [
        {
            "author": {
                "displayname": "konrad", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "0d35e7a4d97b11e49020005056041008", 
                "url": "thought-bubble.herokuapp.com/main/konrad/0d35e7a4d97b11e49020005056041008/"
            }, 
            "comments": [], 
            "content": "fasdf", 
            "content-type": "", 
            "description": "", 
            "guid": "33b311fed97b11e48356005056041008", 
            "origin": "", 
            "pubdate": "2015-04-03 14:39:10.451755+00:00", 
            "source": "", 
            "title": "asdf", 
            "visibility": "public"
        },  
        {
            "author": {
                "displayname": "btrinh", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "42567a5b-81b8-4962-a9d7-2b558b9da5c9", 
                "url": "thought-bubble.herokuapp.com/main/btrinh/42567a5b-81b8-4962-a9d7-2b558b9da5c9/"
            }, 
            "comments": [], 
            "content": "Weekend shmeekend", 
            "content-type": "", 
            "description": "", 
            "guid": "10f3c573-8c42-44a0-8e7c-c0a1303141ed", 
            "origin": "", 
            "pubdate": "2015-04-04 08:21:18.507777+00:00", 
            "source": "", 
            "title": "Second post", 
            "visibility": "public"
        }
    ]
    }
---
<a name=p3 /> 
__4. Get Posts By Author Visible to Currently Authenticated User:__ Status: ```Online```  

GET to /main/api/getpostsbyauthor/

>GET /main/api/getpostsbyauthor/?authorid=42567a5b-81b8-4962-a9d7-2b558b9da5c9 HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u <user>:<host>:<password> --request GET 'http://thought-bubble.herokuapp.com/main/api/getpostsbyauthor/?authorid=42567a5b-81b8-4962-a9d7-2b558b9da5c9'

__Responds with:__

    {
    "posts": [
        {
            "author": {
                "displayname": "btrinh", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "42567a5b-81b8-4962-a9d7-2b558b9da5c9", 
                "url": "thought-bubble.herokuapp.com/main/btrinh/42567a5b-81b8-4962-a9d7-2b558b9da5c9"
            }, 
            "content": "Weekend shmeekend", 
            "content-type": "", 
            "description": "", 
            "guid": "10f3c573-8c42-44a0-8e7c-c0a1303141ed", 
            "origin": "", 
            "pubdate": "2015-04-04 08:21:18.507777+00:00", 
            "source": "", 
            "title": "Second post", 
            "visibility": "public"
        }, 
        {
            "author": {
                "displayname": "btrinh", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "42567a5b-81b8-4962-a9d7-2b558b9da5c9", 
                "url": "thought-bubble.herokuapp.com/main/btrinh/42567a5b-81b8-4962-a9d7-2b558b9da5c9"
            }, 
            "content": "This is my first public post!", 
            "content-type": "", 
            "description": "", 
            "guid": "5b83757e-3eb1-4326-bf8f-df1d295bbd30", 
            "origin": "", 
            "pubdate": "2015-04-04 03:31:36.328004+00:00", 
            "source": "", 
            "title": "Hi everyone!", 
            "visibility": "public"
        }
    ]
    }
---
<a name=p4 />
__5. Get all authors from our server location:__ Status:```Online``` 

GET to http://thought-bubble.herokuapp.com/main/api/getallauthors/

>GET /main/api/getallauthors/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

     curl -u btrinh:thought-bubble.herokuapp.com:a 'http://thought-bubble.herokuapp.com/main/api/getallauthors/'

__Responds with:__

    {
    "authors": [
                {
                        "displayname": "btrinh", 
                        "host": "thought-bubble.herokuapp.com", 
                        "id": "42567a5b-81b8-4962-a9d7-2b558b9da5c9", 
                        "url": "thought-bubble.herokuapp.com/main/btrinh/42567a5b-81b8-4962-a9d7-2b558b9da5c9"
                }
    ]
    }

---  
 <a name=p5 />
__6.Make a friend request POST:__ Status:```Online``` 

POST to http://thought-bubble.herokuapp.com/main/api/newfriendrequest

>POST /main/api/newfriendrequest/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl http://127.0.0.1:8000/main/api/newfriendrequest/  -X POST  -H "Content-Type: application/json"  -H "Accept: */*"  -d '{"query":"friendrequest",
    "author":{
    "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
    "host":"http://127.0.0.1:8000/",
    "displayname":"Greg"
    },
    "friend": {
                 "id":"ef6728777e36445d8d45d9d5125dc4c6",
                 "host":"http://127.0.0.1:8000/",
                 "displayname":"Lara",
                 "url":"http://127.0.0.1:8000/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
           }
    }'

----
<a name=p6 /> 
__7. GET Post if FOAF:__ Status:```Online```  

POST to  http://thought-bubble.herokuapp.com/main/api/Foafvis/

>POST /main/Foafvis/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u admin:host:admin http://thought-bubble.herokuapp.com/main/api/Foafvis/  -X POST  -H "Content-Type: application/json"  -H "Accept: */*"  -d '{"query":"getpost","id":"c5dfe13b15084fd49e08c90f8b244537",
    "author":{
    "id":"d8634b9e2e304323ab18ad16eae7a9fe",
    "host":"http://thought-bubble.herokuapp.com/",
    "displayname":"mrX"
    },
    "friends":[
    "073da573c0794ddb85cfd9800dd56196",
    "40e454acecf84e7684771031c3c78751"
    ]
    }'

__Responds with:__   

    {
    "author": {
        "displayname": "btrinh", 
        "host": "thought-bubble.herokuapp.com", 
        "id": "213f6df00cbe41bbb0e888a62d5780ae", 
        "url": "thought-bubble.herokuapp.com/main/btrinh/213f6df00cbe41bbb0e888a62d5780ae/"
    }, 
    "comments": [], 
    "content": "foaf btrinh", 
    "content-type": "", 
    "description": "", 
    "guid": "c5dfe13b15084fd49e08c90f8b244537", 
    "origin": "", 
    "pubdate": "2015-03-26 22:58:15.822405+00:00", 
    "source": "", 
    "title": "btrinh FOAF", 
    "visibility": "FOAF"
    }
---
<a name =p7 />  
__8.Ask a service if anyone in the list is a friend:__ Status:```Online``` 

POST to 

http://thought-bubble.herokuapp.com/main/api/checkfriends/?user=9de17f29c12e8f97bcbbd34cc908f1baba40658e

>POST /main/api/checkfriends/?user=ef6728777e36445d8d45d9d5125dc4c6/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl http://127.0.0.1:8000/main/api/checkfriends/?user=ef6728777e36445d8d45d9d5125dc4c6  
    -X POST  -H "Content-Type: application/json"  -H "Accept: */*"  -d 
    '{"query":"friends",
      "author":"ef6728777e36445d8d45d9d5125dc4c6",
      "authors":[
      "539b65f2d76d0327dc45bf6354cda532",
      "c55670261253c5ce25e22b47a34629dd",
      "9e4ac346d9874b7fba14f27b26ae45bb", 
      "71582e8e0b0440d8b2cd9a5776d64c05" ]
    }'

__Responds with:__   

    {"query": "friends", 
     "author": "ef6728777e36445d8d45d9d5125dc4c6",
     "friends": [
                     "9e4ac346d9874b7fba14f27b26ae45bb", 
                     "71582e8e0b0440d8b2cd9a5776d64c05"
                ] 
     }

---
 <a name =p8/>  
__9.Get a response if friends or not__: Status ``Online``` 

GET to

http://thought-bubble.herokuapp.com/main/api/getfriendstatus/?user=ef6728777e36445d8d45d9d5125dc4c6/9e4ac346d9874b7fba14f27b26ae45bb/

>GET /main/api/getfriendstatus/?user=ef6728777e36445d8d45d9d5125dc4c6/9e4ac346d9874b7fba14f27b26ae45bb/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u <username>:<host>:<password> --request GET '/main/api/getfriendstatus/?user=<uuid of user A>/<uuid of user B>'

    eg.   curl -u admin:thought-bubble.herokuapp.com:admin --request GET '/main/api/getfriendstatus/?user=ef6728777e36445d8d45d9d5125dc4c6>/9e4ac346d9874b7fba14f27b26ae45bb'

__Responds with:__

    {"query": "friends"
     "authors": [
         "ef6728777e36445d8d45d9d5125dc4c6", 
         "9e4ac346d9874b7fba14f27b26ae45bb"
     ], 
     "friends": "YES" 
    }

  * Otherwise returns "NO" for friends

---
<a name=p9 />  
__10: Basic Auth:__  Status: ```Online```
With the exception of our title page, login, register page, and contact us all module access requires basic auth to get in.

For example: GET to http://thought-bubble.herokuapp.com/main/api/getposts/ requires authentication

>GET /main/api/getposts HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Authentication: < yourBase64StringHere >

The Base64String is made by Base64ing the following string composition:  

      'username' + ':' + 'host' + 'password'

Where the host is defined as your web service. (e.g. thought-bubble.herokuapp.com is ours)

In your curl you specify this as:  

    curl -u username:host:password < Your Request Here >