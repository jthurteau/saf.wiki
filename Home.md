WReST is a specification for handling large and small application development using the Structured Authoring Framework. PHP is a great language, programming with it shouldn't be hard! SAF is designed to me a minimally invasive, maximally empowering application framework. WReST is a template for how to get the most out of SAF.

The primary purpose of WReST/SAF is to provide a powerful, but low-barrier entry into PHP application development. Initially Zend Framework was a decent option for this but over time has grown into a more unwieldy, enterprisey, tool-reliant solution. It is powerful but not low-barrier (or well documented).

SAF provides many of the same core functions for quickly putting together an application, but sticking to and better supporting a "use only what you need" philosophy.

# How To

1. Put the files in an Installation Path (ideally not web accessible).
2. Setup a document root or mapping (e.g. in Apache) into the Public Path.
3. Create any needed Dot Files, and/or a Localization File.
4. Extend the Application class with your own run() method.
5. Setup a Configuration File.
6. Use only the components you need, extend existing facilities when it makes sense, roll your own when you want.
7. ReST!

# What Is...

## Pages

### Index Page

The main PHP file loaded for all access to a given application. Placed in the public path. Depending on how your web server is configured to route/rewrite request URLs, you may have zero or more _Router Pages_ all including the Index Page.

### Router Pages

These files define additional entry points into the application (primarily when using Apache Multi-views). Each router page (.php file) should defined a ROUTER_NAME constant and then include the Index Page. It is not recommended to do **anything else** in the Router Page. The ROUTER_NAME can be used by the Application (normally using the Application_Plugin_Router class) to direct the request to a specific Controller (in the case of an MVC system, or more generically short-cut behavior in some way to simplify the structure of requests).

## Dot File

Any file beginning with a period (.) is a "dot file". Some constants can be stored and loaded from dot files using kickstart::defineLoad()

## Localize File

As a convention, it is recommended to put any quirky accommodations that must be made to the local environment into a single localize.php file at the root of the public path. These files should not be pushed out to public distros.

## Constants

### Install Path

INSTALL_PATH, a constant defining the fully qualified local path to the installation of the application. There should be a /application and /library folder inside the install path. If no _Public Path_ is specified, it is assumed that /public is also a folder directly in install path.

### Public Path

PUBLIC_PATH, a constant defining where the public files for the application are held.

### Library Path

LIB_PATH, a constant defining where library files are found (by default). Autoloading includes LIB_PATH as on of the places to automatically look for files.

### Start Time

APPLICATION_START_TIME, a constant indicating when the application began to run. It may be declared any time before Kickstart, otherwise the Kickstart process will define it. Used to determine execution time for logging purposes.

## Core Patterns

### Application

The core object in Wrest is the Application Object. Applications take requests, perform operations, and give a response. Wrest is designed to be highly flexible, so any given instance could range from being a single massive Application that handles everything to an array of simple Applications working together to provide discreet services that can be aggregated. Applications have a Name, Configuration Environment, and Configuration File. The name determines which object in the Application Path is instantiated to run the application. The Configuration Environment (e.g. production, development, etc.) determines which section of the Configuration File to use.

By default, Applications will (before processing the request):

1. initiate Kickstart (universal startup tasks), then 
2. load the specified section from the Configuration File, 
3. initialize debugging/error handling, and also 
4. load any Application Plug-ins, finally
5. running a Bootstrap (mode specific tasks). 

This behavior can be overridden in the application class.

Application(s) have (static)::load(), start(), and (abstract)->run() methods. Generally speaking, in normal execution you should call ::load() and then optionally start() and the Bootstrap should call the application's run() method. There are cases in Unit Testing where calling an application's run() method directly is appropriate.

### Kickstart

The Kickstart Class is a static utility class for handling any startup tasks that are considered "universal" (needed regardless of the application's mode of execution, e.g. HTTP or command line). It handles instantiation of environmental (global) constants and auto-loading. It can, in some cases based on environmental constants, initialize Debugging.

In any given application execution, Kickstart may only be run (using the Kickstart::go() method) once.

### Bootstrap

The Bootstrap Class is an object for handling startup tasks for an Application's chosen mode of execution (e.g. HTTP or command line). Bootstraps help insulate the Application from direct access to the PHP environment to provide better Unit Testing facilities and reliable multi-application systems. They also abstract the Application's operations from the particulars of the mode of execution so the same application can easily handle requests in multiple modes. The Bootstrap formulates the Request to provide the Application, and handle the Response. 

The Bootstrap handles execution termination when appropriate. By default this means the first Bootstrap will register itself as the "Root Strap", and any subsequent Bootstraps will return the Application's response while the Root Strap will terminate PHP execution.

### Debug

The Debug static utility class is designed to handle debugging and error handling needs. It can work with other plug-ins to extend the base behavior (such as adding logging), and is highly configurable (and optional).

### Config

The Config static utility class is designed to help load and parse configuration information for the Application. By default this is handled in an XML file, but other formats will be supported (e.g. ini, JSON, DB, etc.). The Configuration for any given application is a map of values, used to control basic behavior and is defined in a hierarchical environment so that the default (usually "production") behavior is defined first, and then any changes for that behavior in other environments (e.g. "development") define only what differs from that default.

### Plugin

Applications can be configured to load zero or more Application Plugins as needed, these are features that might be core to many applications, but not universally so, including: Database Management, Logging, Routing, and more.

## Application Plugins

### Routing (including MVC)

### Database Management

### Logging

## Sessions

Sessions are a PHP feature specific to the HTTP mode. As such, they are handled by the HTTP Bootstrap (and not the Commandline Bootstrap). Applications that use sessions can expect to be given the Session as part of the Request from the Bootstrap. To preserve insulation (i.e. make Unit Testing and multi-application systems reliable) it is recommended that Applications use the Session Object from the Request (extending your own as needed) and not use native Session methods directly. 

A Request with a NULL Session Object (also recommended is the ::sessionAvailable() method), indicates that Session functionality is not available in the current environmental mode.