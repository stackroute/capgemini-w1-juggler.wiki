**Objective:**
           In this Micro-service, customer can be able to search for movies by Movie name, cast, language and genre. 

**Description:**
          In this Micro-service ,we fetch the data(movie-details) provided by the distributor and theatre-details provided by the theatre-owner from the message bus. When we search for the particular movie or location from the web-page then it gives the details required by the customer.  
![](https://lh3.googleusercontent.com/jUPSbBgnMf9ZNGXQYQskra_fe0U8-f_UPKRJkiWeUbb6LtgPUs2hirJpf3qIs_V0kSsnExL4uJqhsxws1cvl=w1301-h678-rw)

**OUTPUT:**


    [{"city":"Bangalore"
       { “MovieName”:“RamLeela”
         {
        “Poster”:“something.com”,
        “ReleaseDate”:“18-08-2018”,
        “MovieDuration”:“2:30:00”,
        “Hero”:“Ranveer”,
        “Heoine”:“Deepika”,
        “Director”:“Stackroute”,
        “Genre”:“[”Romance",“Action”]",
        “Synopsis”:“A heroine mad for hero fights against all the hurdles and losses him”,
        “Format”:“7D”,
        “Language”:“["Telugu","Tamil","English"]”
        "theaters":
              [
                “theatre name”:“PVR”,
                {
                “theatre city”:“Bangalore”,
                “theatre location”: “koramangala,3-5-123,opposite:stackroute”,
                “Types of seats”: “platinum,gold,silver”,
                “Number of shows”: “4”
                "show-timings":"[10am, 2pm, 6pm, 10pm]",
                "seat-layout":"layout.jpg",
                "types-of-seats":["platinum","gold","silver"],
                "no.of seats":"100",
                "ticket-prices":"[{
                                 "weekdays":{
                                             "platinum":"150",
                                             "gold":"100",
                                             "silver":"50"
                                             },
                                 "weekends":{
                                            "platinum":"200",
                                            "gold":"150",
                                            "silver":"50"                     
                                            }
                                 }]",
               "booking-end-date":"27/08/2018"
             }
              “theatre name”:“Asian”,
             {
               “theatre city”:“Bangalore”,
               “theatre location”: “koramangala,3-5-123,opposite:stackroute”,
               “Number of seats”: “100”,
               “Types of seats”: “platinum,gold,silver”,
               “Number of shows”: “4”
               "show-timings":"[10am, 2pm, 6pm, 10pm]",
                "seat-layout":"layout.jpg",
                "types-of-seats":["platinum","gold","silver"],
                "no.of seats":"100",
                "ticket-prices":"[{
                                 "weekdays":{
                                             "platinum":"150",
                                             "gold":"100",
                                             "silver":"50"
                                             },
                                 "weekends":{
                                            "platinum":"200",
                                            "gold":"150",
                                            "silver":"50"                     
                                            }
                                 }]",
               "booking-end-date":"27/08/2018" 
             } 
          ]
       }
      } } ]



