**Objective:**
           In this Micro-service, customer can be able to search for movies by Movie name, cast, language and genre. 

**Description:**
          In this Micro-service ,we fetch the data(movie-details) provided by the distributor and theatre-details provided by the theatre-owner from the message bus. When we search for the particular movie or location from the web-page then it gives the details required by the customer.  
![](https://lh3.googleusercontent.com/jUPSbBgnMf9ZNGXQYQskra_fe0U8-f_UPKRJkiWeUbb6LtgPUs2hirJpf3qIs_V0kSsnExL4uJqhsxws1cvl=w1301-h678-rw)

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
 











