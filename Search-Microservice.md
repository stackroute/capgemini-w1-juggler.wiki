**Objective:**
           In this Micro-service, customer can be able to search for movies by City Name,Movie Name. 

**Description:**
          In this Micro-service ,we fetch the data(movie-details and theatre details)  provided by the movie-schedule from the message bus. When we search for the particular movie or location from the web-page then it gives the whole details to the user.  
![](https://lh3.googleusercontent.com/jUPSbBgnMf9ZNGXQYQskra_fe0U8-f_UPKRJkiWeUbb6LtgPUs2hirJpf3qIs_V0kSsnExL4uJqhsxws1cvl=w1301-h678-rw)
**Input**
{
“TheatreId”:“1”,
“TheatreName”:“PVR”,
“TheatreCity”:“Bangalore”,
“TheatreLocation”: “koramangala,3-5-123,opposite:stackroute”,
“TheatreLicenseNo.” : “1006A”,
“NumberOfSeats”: “100”,
“TypesOfSeats”: [{"platinum":“25”,“gold”:“50”,“silver”:"25"}],
“SeatLayout”:“some file"
“MovieName”:"RamLeela"{
“MovieTitle”:“RamLeela”,
“Poster”:“something.com”, 
“ReleaseDate”:“22/08/2018”, 
“MovieDuration”:“2:30:00”, 
“Hero”:“Ranveer”, 
“Heoine”:“Deepika”, 
“Director”:“Stackroute”, 
“Genre”:[“Romance”,“Action”], 
“Synopsis”:“A heroine mad for hero fights against all the hurdles and losses him”, 
“Format”:“2D”, 
“Language”:[“Telugu”,“Tamil”,“English”]
},
“ShowNumber”:“4”,
“ShowTimings”:[“10am”, “1pm”, “6pm”, “10pm”],
“TicketPrices”:{
“Weekdays”:{"platinum":“150”,“gold”:“100”,“silver”:"70"},
“Weekends”:{"platinum":“200”,“gold”:“150”,“silver”:"100"}
},
“BookingEndDate”:“29/08/2018”
} 
**OUTPUT:**
    {
        "cityId":"1",
        "cityName": "Banglore",
         "movieList": [
       {
           "id": "1",
           "movieName": "AnnaBond",
           "moviePoster": null,
           "synopsis": null,
           "movieReleasedate": null,
           "movieDuration": null,
           "language": [
               "telugu"
           ],
           "movieGenre": null,
           "format": null,
           "hero": "appu",
           "heroine": "priyamani",
           "director": "vishnu",
           "theatres": [
               {
                   "theatreId": 0,
                   "theatreName": "abc",
                   "theatreLocation": "koramangala",
                   "theatreCity": null,
                   "seatLayout": null,
                   "shows": [
                       {
                           "showTimings": [
                               "10",
                               "1"
                           ]
                       }
                   ]
               },
               {
                   "theatreId": 0,
                   "theatreName": "abc",
                   "theatreLocation": "koramangala",
                   "theatreCity": null,
                   "seatLayout": null,
                   "shows": [
                       {
                           "showTimings": [
                               "10",
                               "1"
                           ]
                       }
                   ]
               }
           ]
         }
       ]}
 











