# Overview
First iteration of the architectural diagram
![](https://github.com/frlundst/IV1201-Design-of-Global-Applications/blob/main/wiki/architecture.jpeg)

Second iteration,expanding in depth on the different services and what needed to be done with them.
![](https://cdn.discordapp.com/attachments/1067022052273430579/1075435588385255534/IV1201_-_architecture2.jpeg)

Final iteration, cut down on some of the bloat that were present in the second iteration and reduced the functions to entities. (We did not end up using this architecture anyway, but it is maybe useful to show)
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

## Microservice Architecture
All of the endpoint calls will be made to the API Gateway for security reasons. The gateway will handle all of the tokens, authorize and grant access or deny access to certain endpoints. All of the internal communication between the API gateway and other microservices will be made through Apache Kafka which makes a message queue for all microservice-calls.

We later realised this architecture was not suitable due to the simplicity of the project. Having a database where all of the tables have a relational is impbossible to build in a microservices architecture without NoSQL. We realised all this half-way through the project. This could have been avoided with some more research. We had already made the API Gateway, Competence and Application microservices.

Another reason for the change is that the costs for the microservice architecture is significally higher than a monolithic architecture. You need a webapp for each microservice which is vwer costly. Another reason if you have a relational database like us, you need to convert it using a document database / NoSQL. Document databases tend to be much more costly than a standard MySQL database (if you look at the products offered by Azure). A load balancer, the service balancing all of the http requests/responses is also a very costly service due to its complexity. It is also costly when looking at time. To set up all of the deployments for each microservice takes a lot of time but also managing all of the applications and databases.

Although microservices is only time consuming in the beginning when setting up all of the applications, databases and CI/CD-pipelines. When all of this is done you get a very scalable whole application. In our use cases there is a thought of making a mobile application of the recruitment system later. The scalability the microservice is in this case very prefferable.

So in the end, the reason for changing architecture is a combination of time, costs but also the size of the project. We felt that the project was a bit too small for making a microservice architecture.

## Monolithic Architecture
We have changed to an old fashioned monolithic architecture. We decided to just keep the gateway and move all of the enteties and controllers from the other microservices into the gateway service. This way there was actually no extra work for changing the architecture.

We have changed due to time, costs and the size of the project.

# Database
Having multiple databases for each service could in our case become a problem since a lot of database queries requires the "JOIN" command. 
Creating multiple databases would be ideal if the project was a lot bigger where a lot of tables would not be related with foreign keys. We have decided to only use one database instead for all of the services.

The initial database from the customer did not include any application table. The group decided to make an application table related to a person with a status column since the customer required to be able to change status of an application.

We have tried to make as little changes as possible since we needed to migrate all of the critical data from the last application. This migration turned out to go great with translating the data to csv files and importing it to the new database.