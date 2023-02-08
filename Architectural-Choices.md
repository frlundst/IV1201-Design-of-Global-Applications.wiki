# Overview
![](https://github.com/frlundst/IV1201-Design-of-Global-Applications/blob/main/wiki/architecture.jpeg)

# Backend


# Database
Having multiple databases for each service could in our case become a problem since a lot of database queries requires the "JOIN" command. 
Creating multiple databases would be ideal if the project was a lot bigger where a lot of tables would not be related with foreign keys. We have decided to only use one database instead for all of the services.