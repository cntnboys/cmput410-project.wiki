Webservice stuff
=================
We have deployed our social distribution project on Heroku and it can be visited at **http://thought-bubble.herokuapp.com** !

__How to connect to our database via settings.py:__

>DATABASES = {

>        'default': {

>        'ENGINE': 'django.db.backends.postgresql_psycopg2',

>        'NAME': 'deglt3tqs5mjfa',

>        'HOST': 'ec2-23-21-187-45.compute-1.amazonaws.com',

>        'USER': 'mwmqqmbieymuyq',

>        'PASSWORD' : '3D8Ruktp2PaYUFFvDE-2jKRhaD',

>        'PORT' : '5432',

>        }
>}

__Database model for posts, friends, authors, and github:__

    CREATE TABLE "posts" (
    "post_id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "post_uuid" char(32) NOT NULL UNIQUE,
    "author_id" integer NOT NULL REFERENCES "authors" ("author_id"),
    "title" varchar(300) NOT NULL,
    "content" varchar(10000) NOT NULL,
    "image" varchar(250),
    "privacy" varchar(20) NOT NULL,
    "date" datetime NOT NULL
    );

    CREATE TABLE "friends" (
    "id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "inviter_id_id" integer NOT NULL REFERENCES "authors" ("author_id"),
    "invitee_id_id" integer NOT NULL REFERENCES "authors" ("author_id"),
    "status" bool NOT NULL,
    UNIQUE ("inviter_id_id", "invitee_id_id")
    );

    CREATE TABLE "authors" (
    "author_id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "author_uuid" char(32) NOT NULL UNIQUE,
    "name" varchar(200) NOT NULL,
    "username" varchar(30) NOT NULL UNIQUE,
    "image" varchar(250),
    "email" varchar(80) NOT NULL UNIQUE,
    "location" varchar(200) NOT NULL,
    "github" varchar(200),
    "twitter" varchar(200),
    "facebook" varchar(200)
    );

    CREATE TABLE "githubstreams" (
    "gh_id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "gh_uuid" char(32) NOT NULL UNIQUE,
    "author_id" integer NOT NULL REFERENCES "authors" ("author_id"),
    "date" datetime NOT NULL,
    "content" varchar(10000) NOT NULL
    );

__JSON Examples for these four tables:__

    # Author JSON layout
    {"author":author
         { "author_id" : ..., 
           "author_uuid" : ...,
           "name": ...,
           "username": ...,
           "image": ...,
           "email": ...,
           "location": ...,
           "github": ...,
           "twitter": ...,
           "facebook": ...
         }
    }

    # Friends JSON layout
    # Friends contains Author JSON objects
    {"friends":friends,
        {"id": ...,
         "inviter_id":< Author objects as shown above >,
         "invitee_id":< Author objects as shown above >,
         "status": ...
        }
    }

    # Posts JSON layout
    {"posts":posts,
        {"post_id": ...,
         "post_uuid": ...,
         "author_id": < Author objects as shown above >,
         "title": ...,
         "content": ...,
         "image": ...,
         "privacy": ...,
         "date": ...
        }
     }

    # Github Streams JSON Layout
    {"github":github,
        {"gh_id": ...,
         "gh_uuid": ...,
         "author_id": < Author objects as shown above >,
         "date": ...,
         "content": ...
        }
     }
    # Use the table references above for the types of each of these fields


__Request and Response Example:__

__Get list of current user's friends:__  
https://thought-bubble.herokuapp.com/main/friends/
> GET /main/friends/ HTTP/1.1  
> Host: thought-bubble.herokuapp.com  
> Content-Type: application/json


    {"friends":friends,
        {"id": 1,
         "inviter_id":< Author objects as shown above >,
         "invitee_id":< Author objects as shown above >,
         "status": True
        }
    } # Status true means they are friends; if false then only follower relationship  

__Get all posts visible to User:__  
https://thought-bubble.herokuapp.com/main/{USERNAME}/posts/
> GET /main/ali/posts/ HTTP/1.1  
> Host: thought-bubble.herokuapp.com  
> Content-Type: application/json

    {"posts":posts,
        {"post_id": 1,
         "post_uuid": "b3a4098b5de94dd08d1672726737a27b",
         "author_id": < Author objects as shown above >,
         "title": "Hey, this is a new post",
         "content": "This is the post's content.",
         "image": "/media/PostImages/cat.jpg",
         "privacy": "Public",
         "date": "2015-03-14T03:02:23.435234Z"
        }
     } # Other posts are grabbed according to date and if this post should be visible to user  

__New Author is Registered:__  
https://thought-bubble.herokuapp.com/main/register/
> POST /main/register/ HTTP/1.1  
> Host: thought-bubble.herokuapp.com  
> Content-Type: application/json

    {"author":author
         { "author_id" : 1, 
           "author_uuid" : "abfa9f0424be4121919b190dd047f3a3",
           "name": "Chun Han Lee",
           "username": "chunhan",
           "image": "/media/PostImages/cat.jpg",
           "email": "chunhan@ualberta.ca",
           "location": "bubble",
           "github": "chunhan",
           "twitter": "chunhan",
           "facebook": "chunhan"
         }
    }  

__Get user's profile page:__  
https://thought-bubble.herokuapp.com/main/{USERNAME}/{USER_ID}/
> GET /main/chunhan/abfa9f0424be4121919b190dd047f3a3/ HTTP/1.1  
> Host: thought-bubble.herokuapp.com  
> Content-Type: application/json

    {"author":author
         { "author_id" : 1, 
           "author_uuid" : "abfa9f0424be4121919b190dd047f3a3",
           "name": "Chun Han Lee",
           "username": "chunhan",
           "image": "/media/PostImages/cat.jpg",
           "email": "chunhan@ualberta.ca",
           "location": "bubble",
           "github": "chunhan",
           "twitter": "chunhan",
           "facebook": "chunhan"
         }
    }  

__Get all friend requests for the current user:__  
https://thought-bubble.herokuapp.com/friendrequest/
> GET /friendrequest/ HTTP/1.1  
> Host: thought-bubble.herokuapp.com  
> Content-Type: application/json

    {"friends":friends,
        {"id": 1,
         "inviter_id":< Follower's Author Object >,
         "invitee_id":< Current User's Author Object >,
         "status": False
        }
    } # Status is false until the invitee follows back

__Example of how we deal with our Author Objects in views.py:__


Essentially, when a GET is called to http://thought-bubble.herokuapp.com/friends we set an author object to the information of the current user

>myAuthorObject = Authors.objects.get(username=request.user, location="bubble")  #where location is our node.

We then query our database for both 

>Friends.objects.filter(inviter_id=myAuthorObject) and Friends.objects.filter(invitee_id=myAuthorObject).

If these are found we check for the status flag, which if true means those two authors are currently friends and this author object is appended to a list called 'items'. Items is then rendered to our 
template which makes it usable in our html page.