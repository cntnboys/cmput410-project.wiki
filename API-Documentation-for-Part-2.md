
> Public Notice: 

      To All Other Groups, Starting Thursday please contact Daniel Phan at djphan@ualberta.ca to get access to 
      our API. Hot fixing the server. Expect Full functionality by 2:00 PM

This will document how other groups access our data in the form specified in example-article.json.

Our Implementation of these calls can be found in [views.py](https://github.com/cntnboys/cmput410-project/blob/master/main/views.py). Additional documents can be found here for the details of our implementation.
Table of Contents
---
1. [Basic Auth](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p0)
2. [Get All Posts](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p1)
3. [Check Response For Friends](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p2)
4. [Check Friends](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p3)
5. [Get post if FOAF] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p4)
6. [Post Friend Request] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p5)
7. [All Posts To Currently Authenticated Author] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p6)
8. [Get Specific Post] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p7)
9. [Posts from a Specific Author Visible to Currently Authenticated User] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p8)
10. [Get all authors from our server location] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-2#p9)

---

__1: Basic Auth:__  Status: ```Online```  <a name=p0 />  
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


__2. Get all posts marked public on the server:__ Status: ```Online ``` <a name=p1 />   

GET to http://thought-bubble.herokuapp.com/main/api/getposts/

>GET /main/api/getposts HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u <username>:<host>:<password> --request GET 'http://thought-bubble.herokuapp.com/main/api/getposts/

__Example Response:__
Dan TODO: Update Example

    {
    "posts": [
        {
            "author": {
                "displayname": "user1", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "ef6728777e36445d8d45d9d5125dc4c6", 
                "url": "thought-bubble.herokuapp.com/main/ng1/ef6728777e36445d8d45d9d5125dc4c6/"
            }, 
            "comments": [],  
            "content": "This is the first post!", 
            "content-type": "", 
            "description": "", 
            "guid": "85e54cf61c8d45c5ac0d7aa31d563ab0", 
            "origin": "", 
            "pubdate": "2015-03-20 06:31:16.069854+00:00", 
            "source": "", 
            "title": "", 
            "visability": "PUBLIC"
        }, 
        {
            "author": {
                "displayname": "user3", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "9e4ac346d9874b7fba14f27b26ae45bb", 
                "url": "thought-bubble.herokuapp.com/main/ng3/9e4ac346d9874b7fba14f27b26ae45bb/"
            }, 
            "comments": [], 
            "content": "Cool! This is the second post", 
            "content-type": "", 
            "description": "", 
            "guid": "99d0603341fe4c49ab6edb8b5a9eaf55", 
            "origin": "", 
            "pubdate": "2015-03-20 06:32:31.405191+00:00", 
            "source": "", 
            "title": "", 
            "visability": "PUBLIC"
        }
        ]
    }
---
__3.Get a response if friends or not__: Status ``Online``` <a name =p2/>   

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
__4.Ask a service if anyone in the list is a friend:__ Status:```Online``` <a name =p3 />  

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
----
__5. GET Post if FOAF:__ Status:```Online```  <a name=p4 /> 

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
__6.Make a friend request POST:__ Status:```Online``` <a name=p5 /> 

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

__Responds with:__

    # If new friend request is create
    200 OK
    
    # If specified friend does not exist
    Friend Request Failed: Friend does not exist.

    # If that friend has already requested to be your friend then the friend request is accepted
    'That user has already requested to be your friend. Accepting their friend request. 200 OK'

    # If you have already requested to be their friend.
    Your previous friend request to that user is still pending approval.

    # If you are already friends.
    You are already friends.

    # If friend request fails.
    Friend request failed.
---
__7.Get all posts of Currently Authenticated user:__  Status:```Online```  <a name=p6 />

GET 127.0.0.1:8000/main/api/author/posts2/ 

__Responds with:__

    { "posts": [ 
    { "author": "{'url': u'thought-bubble.herokuapp.com/main/cam1/5e3a48391a7f417b8757f32cdb1ab30c/',
                  'host': 'thought-bubble.herokuapp.com', 
                  'displayname': 'cam1', 
                  'id': '5e3a48391a7f417b8757f32cdb1ab30c'}",
     "comments": [ { "author": { "displayname": "cam1",
                                 "host": "bubble",
                                 "id": "5e3a48391a7f417b8757f32cdb1ab30c" },
                    "comment": "comment test", 
                    "guid": "8839b8a9599842f3b68b3371034f7c0a", 
                    "pubDate": "2015-03-25 20:27:42.489122+00:00" } ], 
                    "content": "post test", "content-type": "", 
                    "description": "", 
                    "guid": "f944118a7eb84c77850f24639288877c", 
                    "origin": "", "pubdate": "2015-03-25 20:27:34.259174+00:00",
                    "source": "", 
                    "title": "hey", 
                    "visability": "public" 
    } 
    ] 
    }
---
__8. Get a Specific Post:__ Status:```Online``` <a name=p7 /> 

GET to http://thought-bubble.herokuapp.com/main/api/getapost/

>GET /main/api/getapost/?postid=37c1792353234b90abe6f4c9e316fab8 HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u admin:host:admin --request GET 'http://thought-bubble.herokuapp.com/main/api/getapost/?postid=37c1792353234b90abe6f4c9e316fab8'

__Responds with:__

    {
    "posts": [
        {
            "author": {
                "displayname": "x", 
                "host": "thought-bubble.herokuapp.com", 
                "id": "d8634b9e2e304323ab18ad16eae7a9fe", 
                "url": "thought-bubble.herokuapp.com/main/x/d8634b9e2e304323ab18ad16eae7a9fe/"
            }, 
            "comments": "[]", 
            "content": "pubb", 
            "content-type": "", 
            "description": "", 
            "guid": "37c1792353234b90abe6f4c9e316fab8", 
            "origin": "bubble", 
            "pubdate": "2015-03-26 21:10:11.457178+00:00", 
            "source": "http://thought-bubble.herokuapp.com/main/getapost/?=37c1792353234b90abe6f4c9e316fab8/", 
            "title": "MRx's public", 
            "visibility": "public"
        }
    ]
    }

---

__9. Get Posts from a Specific Author Visible to Currently Authenticated User:__ Status:```Online``` <a name=p8 />

GET to http://thought-bubble.herokuapp.com/main/api/getpostsbyauthor/

>GET /main/api/getpostsbyauthor/?authorid=d8634b9e2e304323ab18ad16eae7a9fe HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u admin:host:admin --request GET 'http://thought-bubble.herokuapp.com/main/api/getpostsbyauthor/?authorid=d8634b9e2e304323ab18ad16eae7a9fe' 

__Responds with:__

    {
    "posts": [
        {
            "author": "{'host': 'bubble', 'displayname': 'x', 'id': 'd8634b9e2e304323ab18ad16eae7a9fe', 'url': 'thought-bubble.herokuapp.com/main/x/d8634b9e2e304323ab18ad16eae7a9fe'}", 
            "content": "pubb", 
            "content-type": "", 
            "description": "", 
            "guid": "37c1792353234b90abe6f4c9e316fab8", 
            "origin": "", 
            "pubdate": "2015-03-26 21:10:11.457178+00:00", 
            "source": "", 
            "title": "MRx's public", 
            "visibility": "public"
        }
    ]
    }



__10. Get all authors from our server location:__ Status:```Online``` <a name=p9 />

GET to http://thought-bubble.herokuapp.com/main/api/getallauthors/

>GET /main/api/getallauthors/ HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl -u admin:host:admin --request GET 'http://thought-bubble.herokuapp.com/main/api/getallauthors/' 

__Responds with:__

    {
    "authors": [
        {
          {'host': 'thought-bubble.herokuapp.com',
               'displayname': 'x', 
               'id': 'd8634b9e2e304323ab18ad16eae7a9fe', 
               'url': 'thought-bubble.herokuapp.com/main/x/d8634b9e2e304323ab18ad16eae7a9fe'
         } 
    ]
    }