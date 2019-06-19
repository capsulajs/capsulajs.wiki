# What is CapsulaHub?

CapsulaHub is part of CapsulaJS project, it is one of CapsulaJS pillars but it can be used stand alone

When working in distributed environment it's very hard to 
* Understand what is the big picture
* See all the assets available 
* Integrate the components together 
* Create app fast using available assets

![micro frontends architecture in practice - reversim 8 10](https://user-images.githubusercontent.com/4359435/50424202-63c5b380-0869-11e9-8d7b-d0c66699d8d6.jpg)

## Hub
CapsulaHub is meant to be the center of the development, Hub for your artifects the one place everyone can see what is going on and contribute.

![image](https://user-images.githubusercontent.com/4359435/50424217-8e177100-0869-11e9-9ead-9fe69c026b4f.png)

## Platform
CapsulaHub is not an App that support a specific flow, CapsulaHub is a platform part of CapsulaJS ecosystem, a micro front-end **run-time environment**. CapsulaHub take into consideration that every rule,team and organization are different we can't assume we know best.

CapsulaHub is a extendable platform with core values around visibility & collaboration, fast development and a **run time** that it will be very easy to create your own services, widgets, flows and enable collaboration.

# Requirements
* Run locally easily with only NodeJS and Modern browser as dependency (in the future we might check stand alone binary or electron)
* Easy option to build for deployment to standard HTTP hosting (CDN)
* Ability to run local & remote artifacts by it self without need to span additional servers manually 
* Pipeline integration
* Layout / grid and possibility to render artifacts. It's very common to need IDE like canvas that allow the user to customized it and static on that the creator will decide on it for the user.  
* Ability to decouple CapsulaHub and the artifacts, when there is an error in any artifact the Hub and non-depended should be able to continue to work  
* Easy to find errors in artifacts and catch integration problems
* Easy to manage and pass configuration
* TBD Sharing
* TBD authentication and authorization, should be plug-able and easy to integrate not provided
* UI toolkit - in case the user want to use same look and feel and should be able to use the same UI framework as
we. The UI toolkit should comprehensive for fast quick and good looking UI development 

