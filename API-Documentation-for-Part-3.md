Get Posts By Author for Currently Authenticated User:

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