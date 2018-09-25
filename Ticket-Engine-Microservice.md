### Ticket-Engine micro-service

Description:
  The process took in this micro-service is to create a new show id based on the received data from screening details and add it to the redis database. The data present in the redis is send to webpage through websocket communication and vice-versa.

Input:
`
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
`
Output:
`{
	"showId": 1,
	"city": "Hyderabad",
	"theatreName": "PVR",
	"movieName": "Billa",
	"bookingDate": "02/12/2018",
	"releaseDate": "23/11/2018",
	"showDate": "01/12/2018",
	"blockedSeats": [{

	}],
	"bookedSeats": [{

	}],
	"rowValues": [{

	}],
	"colValues": [{

	}]

}
`

 