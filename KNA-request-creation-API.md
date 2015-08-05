# Initial GET requests

***
* For starting request creation FRONTEND must create GET request in format GET /number HTTP/1.1 where `"number"` consists field with information about current number of the request.

* Then from the FRONTEND part must be GET request in format GET /orbit_flag HTTP/1.1 where `"orbit_flag"` consists field with information about list of the possible orbit types (`'y','n','p'`) in format:


>    [
>
>        {"name": "upward", "code": "y"},
>
>        {"name": "downward", "code": "n"},
>
>        {"name": "any", "code": "p"}
>   ]


* Then from the FRONTEND part must be GET request in format GET /devices HTTP/1.1 where `"devices"` consists list of the devices with its modes in format:

>
>    [

>        {

>            "name": "Wave probe WP(count3)",

>            "code": "WP0000",

>            "modes": [

>               {
>                   "name": "700 Hz Frequency",
>                   "code": "MODE1",
>                   "data_speed": 50,
>                   "power": 10.0
>               }
>           ]
>
>        },...
>
>    ]
>

"data_speed" - integer files in **bit per second**

"power" - float data in "W" (Вт, Ваты)

# POST request for Request creation

At the next part we should create POST request with information in JSON format. This JSON format utilized by us for request creation (POST request). To create this type of the request we use URL with name looks like **http://domain_name/request/.**
***


> 
>    {
>
>       "number": 2,
>
>        "date_start": "2015-07-15",
>
>        "date_end": "2015-07-16",
>
>        "orbit_flag": "y",
>
>        "latitude_start": "30.0",
>
>        "longitude_left": "0.0",
>
>        "longitude_right": "359.0"
>    }

# POST request for Device switch creation

At the next part we should create POST request with information in JSON format. This JSON format utilized by us for request creation (POST request). To create this type of the request we use URL with name looks like **http://domain_name/devswitch/.**

      

>            {
>
>                "request_number": 2,
>
>                "time_delay": "00:00:01",
>
>                "time_duration": "00:00:30",
>
>                "argument_part": "qwe",
>
>                "device": "Wave probe WP(count3)",
>
>                "mode": "5KHz Frequency",
>
>                "power_amount": 10.0,
>
>                "data_amount": 128
>
>            }
>
>       

"power_amount" - float number in "W * hour" (You should multiply mode power to duration in hours)

"data_amount" - integer in **byte** (You should multiply data speed to duration in seconds / 8) 

### All of fields have must be filled by typing corresponding information.

Field `"number"` should be unique number of the request.

Field `"date_start"` should be filled by information of the start processing date of the request.

Field `"date_end"` should be filled by information about end of the processing request. 

Field `"orbit_flag"` can posses the value of `'y'`,`'n'` or `'p'` - upward orbit, downward orbit, any orbit correspondingly. 

Field `"latitude_start"` should be filled by information about processing session starting point. 

Fields `"longitude_left"&"longitude_right"` should be filled by information about longitude range measures of the starting point processing session. 

Field `"switches"` contains dictionary with information about devices switches.

Field `"time_delay"` should be filled by information about time delay before switching on power supply of the device. 

Field `"time_duration"` should be filled by information about power supply duration of the device. 

Field `"argumet_part"` should be filled by information about additional information. 

Field `"device"` which choose from lists in upper part of this text. 

Field `"mode"` which choose from lists in upper part of this text.  