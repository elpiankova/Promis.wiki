This JSON format utilized by us for request creation (POST request). To create this type of the request we use URL with name looks like http://<domain_name>/request.

All of fields have must be filled by typing corresponding information.
Field "number" should be unique number of the request. Field "date_start" should be filled by information of the start processing date of the request. Field "date_end" should be filled by information about end of the processing request. Field "orbit_flag" can posses the value of 'y','n' or 'p' - upward orbit, downward orbit, any orbit correspondingly. Field "latitude_start" should be filled by information about processing session starting point. Fields "longitude_left"&"longitude_right" should be filled by information about longitude range measures of the starting point processing session. Field "switches" contains dictionary with information about devices switches.

Field "time_delay" should be filled by information about time delay before switching on power supply of the device. Field "time_duration" should be filled by information about power supply duration of the device. Field "argumet_part" should be filled by information about additional information. Field "device" which choose from lists in upper part of this text. Field "mode" which choose from lists in upper part of this text.   
`{
        "number": 2,
        "date_start": "2015-07-15",
        "date_end": "2015-07-16",
        "orbit_flag": "y",
        "latitude_start": "30.0",
        "longitude_left": "0.0",
        "longitude_right": "359.0",
        "switches": [
            {
                "time_delay": "00:00:01",
                "time_duration": "00:00:30",
                "argument_part": "qwe",
                "device": "Wave probe WP(count3)",
                "mode": "5KHz Frequency"
            }
        ]
}`