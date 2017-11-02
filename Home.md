# SensorWeb
blah blah blah blah blah

# Requests
* Post Leafnode readings
  * URL: /api/homenode/#uniqueid#/   
  * Method: POST   
  * Body: Format the body of the request like this  

    ```
    {   
       "leafnodes":[  
           {  
             "id": 1,  
             "value": 452.512  
          },  
          {  
            "id": 4,  
            "value": 235.151  
          },  
          {  
            "id": 72,  
            "value": 412.51  
          },  
          {  
            "id": 24,  
            "value": 412.152  
          }  
       ]  
    }
* Get Leafnode Path
  * URL: /api/homenode/#homenodeid#/leafnode/#leafnodeid#/path  
  * Method: GET  
  * Response from the server, zeros will be padded onto the end of the array to make it 30 long.  
    `[5, 2, 5, 7, 1, 0,0,0,0...0]`