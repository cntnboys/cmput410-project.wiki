Description Sending, Recieving (what we have)

Curl Tests

  * The curl test file can be found [here](https://github.com/cntnboys/cmput410-project/blob/master/curlcomms.sh)
  * The command to run them is ``` ./curlcomms.sh ``` or ``` bash curlcomms.sh ```
  * This outputs to terminal or a file called ```results``` in the project directory. Example of results link [here](https://github.com/cntnboys/cmput410-project/blob/master/results)

Get requests (in main/views.py)

* The functions that implement getting data from other groups follow the following general guidelines
* The headers specified are Authentication (an encoded string containing the user and password, as well as the host in the format user:host:password) as well as the Host (same as the host in the authentication)
* the 'requests' module is used to perform a get for a given api url (example:  r = requests.get(url, headers=headers))
* the received json object is loaded and processed (example: save all the returned author objects)

Post requests (in main/views.py)

* The functions that implement posting data to other groups (example, send authors data to confirm firendships) follow the following general guidelines
* The headers specified are Authentication (an encoded string containing the user and password, as well as the host in the format user:host:password), the Host (same as the host in the authentication), the Content-Type as application/json, as well as the Accept header
* the 'requests' module is used to perform a post for a given api url (example:  r = requests.post(url, data=data, headers=headers))
* the received response as a json object is loaded and processed (example: update friendship relationships)