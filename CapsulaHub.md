# Introduction
## Background
CapsulaHub is part of CapsulaJS project, it is one of CapsulaJS pillars but it can be used stand alone.

One of the biggest pains of micro-frontends is that you don't have run time environment and you are force to wait for application in other to interact or integrate with the different peaces. Also microservices run time environment are limited because you can't interact with it in flexible and comfortable way.Beside that it's expensive to create tools and utilities

![micro frontends architecture in practice - reversim 8 10](https://user-images.githubusercontent.com/4359435/50424202-63c5b380-0869-11e9-8d7b-d0c66699d8d6.jpg)

CapsulaHub Goals are:
- Reduce the pain of microservices as much as possible by creating run time environment
- Create application fast using hub as infra
- Encourage collaboration between the teams

## What is CapsulaHub?

CapsulaHub is meant to be the center of the development, Hub for your artifects the one place everyone can see what is going on and contribute.

![image](https://user-images.githubusercontent.com/4359435/50424217-8e177100-0869-11e9-9ead-9fe69c026b4f.png)

CapsulaHub is not an App that support a specific flow, CapsulaHub is a platform part of CapsulaJS ecosystem, a micro front-end **run-time environment**. CapsulaHub take into consideration that every rule,team and organization are different we can't assume we know best.

CapsulaHub is a extendable platform with core values around visibility & collaboration, fast development and a **run time** that it will be very easy to create your own services, widgets, flows and enable collaboration.

# Requirements
## Run
CapuslaHub is a static web page, SPA, that can be integrate with local or remote: services, components, widgets are any other artifacts.
- The application should be able run on any modern browser
- The application should be able run on standard HTTP hosting (CDN)
- The user should be able to run the application locally with only nodejs as dependency
- In the future we might check stand alone binary or electron
## Workspace
Workspace is CapsulaHub project, a place that the user can run all of his artifacts integrate it with each other and CapsulaHub itself, witch means that CapsulaHub platform abilities will be available for any artifact running on top of it.

**Loading / running artifacts**  
* Load any kind of artifacts that can be run on browser
* Support loading from any standard HTTP hosting
* Support loading local artifacts without need to span additional servers manually 
* When there is an error in any artifact the Hub and non-depended should be able to continue to work  
* Easy to find errors in artifacts and catch integration problems
* The workspace must able to load artifacts **as is** without any requirements from the user

**UI**  
* Layout / grid and possibility to render artifacts. It's very common to need IDE like canvas that allow the user to customized it and static on that the creator will decide on it for the user. 
* UI toolkit - in case the user want to use same look and feel and should be able to use the same UI framework as we. The UI toolkit should comprehensive for fast quick and good looking UI development


**integration points**
Workspace will provide **optional**  for: 
* Configuration, 
* Rendering, 
* Register Service and consume a service. 
* Integration to develop team pipeline via Env Service so it will be very easy to create apps that reflected the develop process
* TBD Sharing

## configuration
CapsulaHub is highly configurable. CapsulaHub should support getting config via files, HTTP and through custom remote service. Any artifact that run on CapsulaHub should be able to use this ability
* Artifacts should be able to create|read|update|delete|list configuration
* Hub and artifacts should be isolated from each other
* TBD manage configuration 

# TBD authentication and authorization, should be plug-able and easy to integrate not provided


