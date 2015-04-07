Running tests
==============
* Our test are located in a file called ```tests.py``` in the file path: ```main/tests.py```
* We are using built in Django testing module (TestCase).
* To run tests do: ```python manage.py test main``` (outside the 'main' directory, in the cmput410-project directory)

* Also, the built in django tests use sqlite3, so in settings.py the following must be uncommented:
DATABASES = {
   'default': {
   'ENGINE': 'django.db.backends.sqlite3',
   'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
   'USER': '',
   'PASSWORD': '',
   'HOST': '',               
   'PORT': '',
 }
 }


and the following must be commented out:
DATABASES = {
     'default': {
     'ENGINE': 'django.db.backends.postgresql_psycopg2',
     'NAME': 'deqvblu3a2v0u9',
     'HOST': 'ec2-107-22-173-230.compute-1.amazonaws.com',
     'USER': 'shijubeknomhcq',
     'PASSWORD' : 'pKlULpGCjvOibbrlt0qNHOtkr4',
     'PORT' : '5432',
 }

}

The tests are categorized into test classes that correspond to the existing models as follows, with the different test cases included in each. When a model object is created, it is saved into the corresponding database table (a database is created and destroyed for the tests). The test methods do not rely on the results of previous test methods - needed objects created/updated as a setup before the test specific objects made and assertions coded. The methods assertTrue/assertFalse/assertEquals are used.

```Tests for Authors```:  

```Create author```:
 - Create two different authors and check that they exist (one with not-required fields (such as image) specified and the other with the not-required fields specified)  

```Aprove an author in the system```:
 - Update the status of an author to true (that is, author can use system)

```Create author restrictions not held```:
 - Create an author with an already existing username and check that record not created
 - Create an author with an already existing email and check that record not created  

```Update author```:
 - Update the username of an existing author and check that the old version no longer exists, but the same record is updated  

```Delete author```:
 - Delete an existing author and try to access the record that no longer exists (also that the number of authors is less by one)

```Tests for Nodes```:
 
```Create node```:
-  Create a new system node and check that it exists

```Create node restrictions not held```: 
- Create a node with an existing url and check that record not created
 
```Update node```:
 - Update the name of an existing node and check that the old version no longer exists, but the same record is updated 

```Delete node```:
 - Delete an existing node and try to access the record that no longer exists (also that the number of nodes is less by one)

```Tests for Posts```:  

```Create post```:
 - Create two posts for an author, with different privacy settings and check that they exist (one with not-required fields (such as image) specified and the other with the not-required fields specified)  

```Create post restrictions not held```:
 - Create a post without referencing an author and check that record not created  

```Update post```:
 - Update the content and privacy setting of an existing post and check that the old version no longer exists, but the same record is updated  

```Delete post```:
 - Delete an existing post and try to access the record that no longer exists (also that the number of posts is less by one)

```Tests for GithubPosts```:  

```Create github post```:
 - Create a github post, which references an existing post of an author

```Create github post restrictions not held```:
 - Create a github post without referencing a post and check that record not created  

```Update github post```:
 - Update the content of an existing github post and check that the old version no longer exists, but the same record is updated  

```Delete github post```:
 - Delete an existing github post and try to access the record that no longer exists (also that the number of github posts is less by one)

```Tests for Friends```:  

```Create friends relationship as 'following'```:
 - Create a friends record for two authors, specifying which author follows the other by means of a flag and check that the new record exists  

```Create friends relationship as 'friend request sent'```:
 - Create a friends record for two authors with a friend request flag suggesting a 'pending request' relationship and check that the new record exists

```Update friends relationship as 'friends'```:
- Create a friends record for two authors with a relationship status of false and friend request flag of true
- Update the existing friend request record, set the 'status' of the relationship to true (these authors are now friends) and check that the old version no longer exists, but the same record is updated  

```Create a friends record restrictions not held```:
 - Create a friends record with two authors that already exist together in a friends record (should be unique together) and check that record not created
 - Create a friends record but provide only one author, not two, and check that record not created   

```Delete friends```:
 - Delete an existing friends record and try to access the record that no longer exists (also that the number of friends records is less by one)

```Tests for Comments (of posts)```:  

```Create comment```:
 - Create a comment of an author for a post and check that the new record exists  

```Create comment restrictions not held```:
 - Create a comment without referencing an author and check that record not created
 - Create a comment without referencing a post and check that record not created  

```Update comment```:
 - Update an existing comment's content and check that the old version no longer exists, but the same record is updated  

```Delete comment```:
 - Delete an existing comment and try to access the record that no longer exists (also that the number of comments is less by one)

```Test Delete Author Delete on Cascade```:  

```Delete author delete on cascade```:  
 - Create two authors 
 - Create a friends relationship
 - Create a post for one author
 - Create a comment for a post (by same author)
 - Delete the author and check that only one author exists, and the friends/post/comment no longer exist