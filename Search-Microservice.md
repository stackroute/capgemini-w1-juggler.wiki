**Objective:**
           In this Micro-service, customer can be able to search for movies by City Name,Movie Name. 

**Description:**
          In this Micro-service ,we fetch the data(movie-details and theatre details)  provided by the movie-schedule from the message bus. When we search for the particular movie or location from the web-page then it gives the whole details to the user.  
![](https://lh3.googleusercontent.com/jUPSbBgnMf9ZNGXQYQskra_fe0U8-f_UPKRJkiWeUbb6LtgPUs2hirJpf3qIs_V0kSsnExL4uJqhsxws1cvl=w1301-h678-rw)

**Input**
{
	"theatreId": "5b8a1b73d264c3204798ebd5",
	"theatreName": "stackroute",
	"theatreLocation": "koramangala",
	"theatreCity": "bangalore",
	"theatreLicenseNo": "100A",
	"numberOfSeats": "100",
	"TypeOfSeats": ["platinum", "gold", "silver"],
	"id": null,
	"movieName": "Vishnu",
	"moviePoster": "url",
	"actors": "some one",
	"actress": "some other",
	"directors": "rajmouli",
	"movieGenres": "Action",
	"synopsis": "great Movie",
	"format": "2D",
	"languages": "Hindi",
	"movieDuration": "02:30:00",
	"movieReleaseDate": "24/09/2019",
	"showNumbers": "4",
	"showTimings": ["10:00", "13:00", "17:00", "20:00"],
	"weekends_Price": ["250", "300", "350"],
	"weekdays_Price": ["200", "200", "300"]
}

**OUTPUT:**
    {
  	"cityId": "1",
  	"cityName": "bangalore",
  	"movieList": [{
  		"id": null,
  		"movieName": "Vishnu",
  		"moviePoster": "url",
  		"synopsis": "great movie",
  		"movieReleasedate": "24/09/2019",
  		"movieDuration": "02:30:00",
  		"language": "Hindi",
  		"movieGenre": "Action",
  		"format": "2D",
  		"hero": "some one",
  		"heroine": "some other",
  		"director": "rajmouli",
  		"theatres": [{
  			"theatreId": "5b8a1b73d264c3204798ebd5",
  			"theatreName": "stackroute",
  			"theatreLocation": "koramangala",
  			"seatLayout": null,
  			"showNumbers": "4",
  			"showTimings": ["10:00", "13:00", "17:00", "20:00"],
  			"weekends_Price": ["250", "300", "350"],
  			"weekdays_Price": ["200", "200", "300"],
  			"numberOfSeats": "100",
  			"TypeOfSeats": ["platinum", "gold", "silver"]
  		}]
  	}]

  }
 











