![](https://drive.google.com/file/d/12WTK1pbEtXkE3jHatRtESjZJ4CaQB7l8/view?usp=sharing)###  Objective:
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
https://drive.google.com/file/d/12WTK1pbEtXkE3jHatRtESjZJ4CaQB7l8/view?usp=sharing