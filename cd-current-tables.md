![](https://cloud.githubusercontent.com/assets/5529824/6220154/e4b6153c-b5ef-11e4-9ff3-6a62b0c3dfdc.jpg)

Tables
====

1. Authors  
  * author_id - auto_increment_id
  * name - charfield, max_length = 200, not null 
  * imagefield - max_length=250, null 
  * location - charfield, max_length = 200
  * github - charfield, max_length = 200
  * twitter - charfield, max_length = 200
  * facebook - charfield, max_length = 200

2. Friends  
  * inviter_id - foreignkey (user, author_id)
  * invitee_id - foreignkey (user, author_id)
  * status - booleanfield

3. Posts

4. Github Stream  
5. Twitter Stream  
6. Facebook Stream  

