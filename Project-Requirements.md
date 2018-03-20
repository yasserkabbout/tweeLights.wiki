# NOTE! This is not the RSD document. This was used only to elaborate some of the functional and non-functional requirements. The RSD (Requirements Specification Document) is available on the code page as a PDF document called tweeLights_RSD.


# Overview
This document lists all the requirements needed for this project development. This document will be used in the design phase in order to design all the system's functionalities effectively. 

# Non-Functional Requirements
**TODO: Elaborate this list**
1. The system should use a raspberry Pi 3.
1. The system should use multi-color LED (RGB) for holiday bulbs.
1. The bulbs should be always connected to the Raspberry Pi 3.
1. The program should be written in Python 2.7 or 3.1.
1. The system shall be both resource-efficient and scalable. That is, as the number of users increases, the system, by adding new resources, should work as if there is only one user. This scalability should be satisfied in a distributed manner. 
1. The system should be usable. In other words, users should not need to be trained to use the system. 
1. In case of any front-end design ideas, the system shall have responsive user interfaces so that it can be more accessible. It shall support modern web browsers such as Firefox or Chrome and their corresponding mobile versions. 
1. The system shall use and contain only open source technologies, libraries, and tools. 
1. The system shall expose an HTTP RESTful API which supports every user interactions which can also be done via the user interfaces of the system. This API shall have complete documentation. 


# Functional Requirements
**TODO: Elaborate this list**
1. The system will be running 24/7 (99% uptime).
1. The system will be collecting tweets mentioning holiday lights' color from tweets on an hourly basis for 24 hours in a day, 7 days in a week.
1. The system will be anlaysing the collected tweets on an hourly basis, then decide upon the most favorite color for the holiday light bulbs.
1. The system will update the LED color on an hourly basis according to its decision in Requirement 3.