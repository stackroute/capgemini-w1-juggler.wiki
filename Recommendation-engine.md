![](https://drive.google.com/open?id=1W_N6y1i5QJ9-Z28xJWbnSYXGddb-D-BV)###  Objective:
To recommend the movies to a registered Customer.

###  Description:
   Typically,our engine is about providing some recommendations to the authenticated user.This is done based on the features like Genre,location and language.When the distributor adds the movie the the node movie is created.When the user registers then the node user is created.

### Nodes       
* movie
* user
* genre
* language
* city

### Relationships
user---follows-->Genre

user--preferredLanguage-->Language

user--livesIn-->city

user--likes-->movie

user--watched-->movie

movie--languageType-->language

movie--releasedIn-->city

movie--ofType-->genre

https://drive.google.com/open?id=1W_N6y1i5QJ9-Z28xJWbnSYXGddb-D-BV