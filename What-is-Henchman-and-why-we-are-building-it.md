## Why we are building Henchman?
How would a user deploy and manage a large number of servers? For an individual instance, the administrator would have to SSH into the host and install the necessary components.  This involves manual configuration and waiting for each component to install and be configured properly.  Now imagine if the administrator had to deploy 50 of these instances.  They would have to either do it manually or find a way to automate the process.  If an error occurred, the administrator would have to backtrack, find out the cause of the error, and to fix all 50 of the instances.  This is when having an orchestration and automation tool which allows the user to deploy/setup multiple system in a predictable and controllable manner become necessary.  Not only will such a tool reduce time, it will also allow the user to specify the necessary procedures to handle errors so each system deploys smoothly.  There are a myriad of orchestration and automation tools already in the market such as Chef, Salt, and Ansible, but we’ll discuss why we chose to make Henchman in a later section.

## What is Henchman?
Henchman is an orchestration and automation tool created in Go, and inspired by Ansible.  Orchestration describes the automated management and coordination of multiple systems.  Automation describes the process of setting up these systems automatically.  

So how does Henchman orchestrate and automate?  It uses plans.  Plans are a collection of tasks to be run on a given set of machines.  Let’s use deploying a web server with a database as an example.  To create a working environment lets use two servers.  One to host the database, and one to host the web server.   In the plan file, there would be a specified host to which the database would be installed, and a host where the web server would be installed.  Each of these hosts will have a predefined list of tasks which will execute in the order needed to setup a working environment.  Henchman orchestrates this deployment by having a set of tasks setup, create, and link both the database and webserver.  Each of those tasks plays into the automation aspect of Henchman as an individual task may acquire the needed packages, while another task installs the system with the right configuration.
(refer to plan section for the example).

If there was an error, they would have to back trace and find out what caused the error.  With Henchman, each step of the process is laid out in a logical order.  If an error does occur, the user can address it, or specify in the plan how to address the problem.  

## Flexible Transports and Dynamic Inventory
Henchman has well-defined interfaces for custom transports and inventories. This allows users to plug in different transports and dynamic inventories based on their use cases. For instance, a small infrastructure might use a static YAML inventory and SSH Transport to orchestrate their YAML plans whereas a distributed system might require installation of henchman agents that might use Protobufs to serialize plans and use a zeromq based system to queue these plans. 

This is still under development and we have SSH Transport and an YAML inventory loader as references to these henchman concepts. 

##Alternatives
