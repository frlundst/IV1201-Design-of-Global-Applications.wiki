# Overview
First iteration of the architectural diagram
![](https://github.com/frlundst/IV1201-Design-of-Global-Applications/blob/main/wiki/architecture.jpeg)

Second iteration,expanding in depth on the different services and what needed to be done with them.
![](https://cdn.discordapp.com/attachments/1067022052273430579/1075435588385255534/IV1201_-_architecture2.jpeg)

Final iteration, cut down on some of the bloat that were present in the second iteration and reduced the functions to entities.
![](https://cdn.discordapp.com/attachments/973339575990767656/1083119518013988944/IV1201_-_Architecture.jpeg)


Additionally the group made use of asta to do additional models for more in depth code architecture, these could not be used eventually due to the asta license expiring.

First iteration of asta diagram
![](https://cdn.discordapp.com/attachments/973339575990767656/1083427524559773736/image.jpg)

with the second one being more in line with the lucidchart diagram.
![](https://cdn.discordapp.com/attachments/973339575990767656/1083429639084589146/image_1_1.jpg)

# Frontend
We decided to make use of Mui for our frontend code, a decision made around the fact that we had previously used similar React components to code webapps. Mui was thus chosen mainly because the group wanted to try it out after hearing good things about the react Component.

## Internalization
We have decides to use text codes for all text on the website. To these text codes we can add any language, allowing for an ease of coding when considering would be users that cannot speak english or swedish and/or prefer another language

# Backend
All of the endpoint calls will be made to the API Gateway for security reasons. The gateway will handle all of the tokens, authorize and grant access or deny access to certain endpoints. All of the internal communication between the API gateway and other microservices will be made through Apache Kafka which makes a message queue for all microservice-calls.

# Database
Having multiple databases for each service could in our case become a problem since a lot of database queries requires the "JOIN" command. 
Creating multiple databases would be ideal if the project was a lot bigger where a lot of tables would not be related with foreign keys. We have decided to only use one database instead for all of the services.