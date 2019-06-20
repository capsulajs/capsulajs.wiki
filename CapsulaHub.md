# Introduction
## Background
CapsulaHub is part of CapsulaJS project, it is one of CapsulaJS pillars but it can be used stand alone.

After we started working with micro-frontends we discovered something is missing. We could write micro-frontends simple, small, independent and isolated but we often saw that not always everything running as expected. Even with high test coverage during when getting to the complete application not all the micro-frontends playing well together like you would expected. The problem was multiplying when we started to work with more teams. The overhead became unbearable, lots of different bits scattered all over like tests, examples, samples, demos, documentation etc. Communication & collaboration inside the team become very hard especially with roles inside E2E feature team and impossible out side of the team. We had to build a lot of tools like sandbox, dashboards, utilities, admins etc.    
      
CapsulaHub came from those pains in order to serve those "mini organization" independent teams and the organization made such a teams and create holistic organization with visibility and collaboration, reduce overhead and create application fast utilizing the existing micro frontends/services.  

![micro frontends architecture in practice - reversim 8 10](https://user-images.githubusercontent.com/4359435/50424202-63c5b380-0869-11e9-8d7b-d0c66699d8d6.jpg)


## What is CapsulaHub?
CapsulaHub is a extendable platform with core values around visibility & collaboration, fast development and a **run time** for your services, widgets, flows and collaborate.

CapsulaHub is meant to be the center of the development, Hub for your artifacts the one place everyone can see what is going on and contribute.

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
* Configuration 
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


