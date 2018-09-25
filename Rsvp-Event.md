
  Objective: Event producer register his event details to invites people.

       Event host login as Event producer with his email and passward, after login he will get his profile page with previously added events (if any). He will add events by entering all details in Event register form, after adding event, Rsvp email service send invitations to all invities email's present in invities variable. 


Input:



    {

        "creatorOfEvent":"Niit",
        "eventName":"2K18",
        "eventType":"rock event",
        "eventDescription":"2k18 is performed to appreciate graduating students",
        "eventDate":"27/09/2018",
        "eventTime":"09:30 Am"
        "no.OfDays:"1",
        "eventDuration":"04:00",
        "guests":["Simanta","Ashutosh","Meghna","Tarangini"],
        "eventAdress":"Niit,koramangala,Banglore",
        "hostEmail":"niit@gmail.com",
        "contactNo.":"1234567891",
        "invities":["mplikitha@gmail.com","jyothirmayee@gmail.com","saishree@gmail.com"

     }





Output:



     {
           "eventId":"1",
           "creatorOfEvent":"Niit",
           "eventName":"2K18",
           "eventType":"rock event",
           "eventDescription":"2k18 is performed to appreciate graduating students",
           "eventDate":"27/09/2018",
           "eventTime":"09:30 Am"
           "no.OfDays:"1",
           "eventDuration":"04:00",
           "guests":["Simanta","Ashutosh","Meghna","Tarangini"],
           "eventAdress":"Niit,koramangala,Banglore",
           "hostEmail":"niit@gmail.com",
           "contactNo.":"1234567891",
           "invities":["mplikitha@gmail.com","jyothirmayee@gmail.com","saishree@gmail.com"

     }














   