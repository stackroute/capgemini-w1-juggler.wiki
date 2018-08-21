In this microservice, the theatre-owner is able to schedule the movie that he wants to play in his theatre by providing the fields like movie id and name, show-timings depends on duration of movie and no. of shows, ticket pricing during weekdays and weekends, start and end date of bookings.

Input: 
`
[{
"theatre-name":"PVR"{
        "movie-name":"Avengers"{
            "release-date":"21/08/2018",
            "duration":"118",
            "format":"2D",
            "language":"English"
}
        "no. of shows":"4",
        "show-timings":"10am, 2pm, 6pm, 10pm",
        "types of seats":"platinum, gold, silver",
        "no. of seats":"100",
        "ticket-prices":{
                "weekdays":{
                         "platinum":"150",
                         "gold":"100",
                         "silver":"70"
}
                "weekends":{
                         "platinum":"200",
                         "gold":"150",
                         "silver":"100"                         
}
}
        "booking-end-date":"27/08/2018"
}
}]
`