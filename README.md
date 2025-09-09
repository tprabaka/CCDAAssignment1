
# Trip Analysis Service using Python-Postgres-Docker

This repository contains the code and the required files to build a simple service that helps to understand the data behind a trip based on the fare and the time taken for that trip. So what we we try to do here essentially is to build a complete service which doen't need seperate commands and procedure for each of the main components of the program because using docker we have connected the components where a single line commands start or stops the service completely.


## Approach and Implementation

1. We have two seperate components one is the Postgres database, and a python app. The Postgres database helps to store the details of the trips including the the time taken for the trip, the fare for the trip an dthe destinartion fo the trip. So the DB has the respective columnns. Now the python app has the functionality to connect to the DB and get the data that is stored inside and do analysis on the data. Here we are trying to find average fare by city and top k trip based on minutes taken per trip. So these analalysis are done by SQL.

2. As we are having two distinct components here we use docker compose to create, manage and delete the components with the help of docker containers and compose. So for tyhe database we create a Postgres container from docker images and define the tables and components needed in the data base. Then we have the python app which helps to connect the DB and execute the sql quries with which abalyze the data in the db.

3. The python app is also defined as an docker image and finally we try to connect both the dockers images using docker compose to coordinate and run together so as to create the service we intend to create.

## Setup and Instructions

The service can be run in two ways, one is either using docker and by using the makerfile commands both achieves the same purpose

### Using Docker

1. After cloning the repo and go into the directory where yuou cloned the repo.
2. Then start the docker desktop app.
3. Then in the terminal enter this command.
```bash
docker compose up --build
```
4. The service will start itself and download the required packages for it to run. The Postgres DB and python app will be connect.
5. The analysis on the db will be done the saved result will be printed out in the terminal.
6. As soon as the analysis is done the process inside the app will be stoppped now we have to stop the docker service
```bash
Press cntrl + c
```
which will exit the docker serive by shutting down the postgres container and python app.

### Using Makerfile

1. After cloning the repo and go into the directory where yuou cloned the repo.
2. Then start the docker desktop app.
3. Then in the terminal enter this command.
```bash
make all
```
4. The service will start itself and download the required packages for it to run. The Postgres DB and python app will be connect.
5. The analysis on the db will be done the saved result will be printed out in the terminal.
6. As soon as the analysis is done the process inside the app will be stoppped and the clean up will be done on the docker service
which will exit the docker serive by shutting down the postgres container and python app.
7. If you just want to build the python app enter the command
```bash
make build
```
8. If you just want to start the whole service enter the command
```bash
make up
```
9. If you just want to stop the docker service enter the command
```bash
make down
```
10. If you just want to clean the service enter the command
```bash
make clean
```

## Output Generation

The out will be generated automatically inside the out directory where we can finds the summary json which contains the analysied data from the database.

## Output we get the service
```bash
{
  "total_trips": 6,
  "average_fare_by_city": [
    {
      "city": "New York",
      "avg_fare": 19.0
    },
    {
      "city": "San Francisco",
      "avg_fare": 20.25
    },
    {
      "city": "Charlotte",
      "avg_fare": 16.25
    }
  ],
  "top trips by minutes": [
    {
      "city": "San Francisco",
      "minute": 28,
      "fare": 29.3
    },
    {
      "city": "New York",
      "minute": 26,
      "fare": 27.1
    },
    {
      "city": "Charlotte",
      "minute": 21,
      "fare": 20.0
    },
    {
      "city": "Charlotte",
      "minute": 12,
      "fare": 12.5
    },
    {
      "city": "San Francisco",
      "minute": 11,
      "fare": 11.2
    },
    {
      "city": "New York",
      "minute": 9,
      "fare": 10.9
    }
  ]
}
```

## Screenshot of the comand line process
![alt text](image.png)

## Reflection

The main thing I learned from this assignment is that usually whenever we build some service for our projects anbd other things. We always had to configure all the seprate componenets and we have to maintain the dependencies correctly because when we are to replicate the same service in someother system the service may not reun due to dependency issues. But with docker it solves the two biggest issue of our normal applicaion one it the shipping of the actual program like db is very easy we just need what needs to be done on that db and get an image and execute duringthe runtime of ther service. The other main advanatge was that dependency iassue as we create the templete for what we want to achieve we can deploy the service without worrying too much about the deopendecy issue as we have bthe infrastruture from the docker. We need only the host to run. I would like to imaprove one thing about this service is that real time analysis feature other than that the service satifies what needs to be in simple trip service.