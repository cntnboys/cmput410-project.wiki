To check out the db yourself type the command: ``python manage.py runserver ``  
then go to browser http://127.0.0.1:8000/admin/   

`` username: MyAdmin ``    
`` password: MyAdmin ``  

Then checkout the sample authors record.  

PROBLEM: maybe Daniel can provide some input (i will also look into it). The output for an object in a table that has a foreign key also includes the entries from the referenced table. This needs to be fixed (see the GithubStreams sample record in the browser).  

To make changes to the db yourself and re-run it, first delete the db.sqlite3 file.
Run the commands:  
`` python manage.py migrate``  
`` python manage.py makemigrations ``  
`` python manage.py createsuperuser ``   
`` python manage.py runserver ``  