# Introduction
## Background
CapsulaHub is part of CapsulaJS project, it is one of CapsulaJS pillars but it can be used stand alone.

After we started working with micro-frontends we discovered something is missing. We could write micro-frontends simple, small, independent and isolated but we often saw that not always everything running as expected. Even with high test coverage during when getting to the complete application not all the micro-frontends playing well together like you would expected. 

**Why it was failing?**  
- Integration always reviling all the mistakes and misunderstandings we did in any point of time. As you have more integrations points it becomes more painful. The best way to handle it is to do it ASAP and in small batches as often as you can
- When you are working in "blackbox" and you not sharing as you go you might find you self, building the wrong thing fast or creating something that is very hard to use. Even sharing inside the team was hard when you don't have application to see or API that you can interact with
- The micro-frontends that we build needed additional stuff in order to operate them. Like admin, dependencies, back-end, config etc. Micro-frontends as independent as they are still are part of larger system and not independent system.
- "Hard to sell" even if one team created something awesome it's doesn't means other team will going to use it. Sometimes it's simply because no one know it's there. Or it's not clear how to use it. Or it very hard to start playing with it.

The problems was multiplying when we started to work with more teams. The **overhead** became unbearable, lots of different bits scattered all over like tests, examples, samples, demos, documentation etc. Communication & collaboration inside the team become very hard especially with roles inside E2E feature team and impossible outside the team. We had to build a lot of tools like sandbox, dashboards, utilities, admins etc.    
      
CapsulaHub came from those pains in order to serve those "mini organization" independent teams and the organization made such a teams and create holistic organization with visibility and collaboration, reduce overhead and create application fast utilizing the existing micro frontends/services. 

*CapsulaHub focus on those pains not all the problems of micro-frontends / distributed development. For other solutions you can check CapsulaJS.

![micro frontends architecture in practice - reversim 8 10](https://user-images.githubusercontent.com/4359435/50424202-63c5b380-0869-11e9-8d7b-d0c66699d8d6.jpg)


## What is CapsulaHub?
CapsulaHub is the center of the development, Hub for your artifacts the one place everyone can see what is going on and contribute.

CapsulaHub is a extendable platform with core values in those topics: 
- **Runtime** for your services, components, widgets, flows etc. You can easily load, run and debug your artifacts.
- **Fast development** You can create application fast using your existing artifacts. You will get application shell and some ready to use features like UI, authentication & configuration. So you will be able to focus on the unique values you need and reduce the overall overhead
- **Visibility & collaboration** Beside general purpose features CapsulaHub will provide capabilities in the domain of Visibility & collaboration. Like sharing, seeing & interacting with artifacts and connecting to your development process.

![image](https://user-images.githubusercontent.com/4359435/50424217-8e177100-0869-11e9-9ead-9fe69c026b4f.png)

# Requirements
## Application
CapuslaHub application is a static web page, SPA that can be lunch from CLI or deploy to and CDN
The application itself is an application shell _[1](https://developers.google.com/web/fundamentals/architecture/app-shell)_ beside the "shell" at this moment application will include a single page "workspace"
- The application should be able run on any modern browser
- The application should be able run on standard HTTP hosting (CDN)
- The user should be able to run the application locally with only nodejs as dependency
- In the future we might check stand alone binary or electron
## Workspace
Workspace is configurable run time, that can load run all artifacts. It used to integrate artifacts with each other and CapsulaHub itself. The integration between artifacts with CapsulaHub, will give the artifacts access to all CapsulaHub platform capabilities.

**Loading / running artifacts**  
* Load any kind of artifacts that can be run on browser
* Support loading from any standard HTTP hosting
* Support loading local artifacts without need to span additional servers manually 
* When there is an error in any artifact the Hub and non-depended should be able to continue to work  
* Easy to find errors in artifacts and catch integration problems
* The workspace must able to load artifacts **as is** without any requirements from the user

**integration points**  
Workspace will provide **optional** integrations for:  
* Configuration (see configuration below)
* Rendering, layout and canvas
* Register Service and consume a service. 
* Integration to develop team pipeline (via Env Service) so it will be very easy to create apps that reflected the develop process (CI/CD)
* TBD Sharing
* TBD SSO

**TBD Multiple workspaces**

## UI
CapsulaHub application will be build on top of UI framework. The UI framework should be comprehensive for quick and good looking UI development with everything with the same look and feel.

**General**
* The theme should be customization globally 

**Canvas** 
IDE like canvas that allow the user to customized the layout on run time
* Tabs
* Divide to areas the canvas horizontally & vertically
* Remove area, the canvas should have at least 1 area. each time area removed to content should move to the next available area.

**Static layout / grid**

## configuration
CapsulaHub is highly configurable. CapsulaHub should support getting config via files, HTTP and through custom remote service. Any artifact that run on CapsulaHub should be able to use this ability
* Artifacts should be able to create|read|update|delete|list configuration
* Hub and artifacts should be isolated from each other
* TBD manage configuration 

# TBD authentication and authorization, should be plug-able and easy to integrate not provided


