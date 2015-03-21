This will document how other groups access our data in the form specified in example-article.json.

__Ask a service if anyone in the list is a friend:__

POST to http://thought-bubble.herokuapp.com/main/checkfriends/?user=9de17f29c12e8f97bcbbd34cc908f1baba40658e

>POST /main/checkfriends/?user=ef6728777e36445d8d45d9d5125dc4c6 HTTP/1.1

>Host: thought-bubble.herokuapp.com

>Content-Type: application/json

    curl http://127.0.0.1:8000/main/checkfriends/?user=ef6728777e36445d8d45d9d5125dc4c6  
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
