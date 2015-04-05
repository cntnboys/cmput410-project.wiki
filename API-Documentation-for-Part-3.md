Table of Contents
---
1. [Get Specific Post] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p0)
2. [Get All Posts](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p1)
3. [All Posts Visible to Currently Authenticated Author] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p2)
4. [Posts By Author Visible to Currently Authenticated User] (https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p3)
5. [Get All Authors](https://github.com/cntnboys/cmput410-project/wiki/API-Documentation-for-Part-3#p4)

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