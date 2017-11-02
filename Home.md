# SensorWeb
blah blah blah blah blah

# Requests
* Post Leafnode readings
 * URL: /api/homenode/<uniqueid>/   
 * Method: POST   
 * Body: Format the body of the request like this  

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
          },
       ]
    }

* Get Leafnode Path