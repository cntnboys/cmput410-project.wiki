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

__JSON Examples for these three tables:__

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
        {< Author objects as shown above >,
                      ...,
                      ...,
                      ...,
        }
    }

    # Posts JSON layout
    {"posts":posts,
        {"post_id": ...,
         "post_uuid": ...,
         "author_id": ...,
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
         "author_id": ...,
         "date": ...,
         "content": ...
        }
     }