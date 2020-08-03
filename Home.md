# Welcome to the Alexbox Wiki!

## Index

* [API Specifications](https://github.com/Booglejr/alexbox/wiki/API-Specifications)
* [Building](https://github.com/Booglejr/alexbox/wiki/Building-Alexbox)
* [Database Specifications](https://github.com/Booglejr/alexbox/wiki/Database-Specifications)
* [Server Configuration](https://github.com/Booglejr/alexbox/wiki/Server-Configuration)

## About Alexbox

![Screenshot](https://github.com/Booglejr/alexbox/raw/assets/images/alexbox.png)

Alexbox is software that enables one schedule media to be played at certain times of the day. 

Right now the project consists of the following components:
1. A frontend.
2. An API for the frontend to talk to. 
3. A server which serves the frontend and API.
4. A SQLite database that the API / Server talks to.
5. A python script that connects between the SQLite database and MPV. (This has not yet been uploaded.) 

**Note**: this software is not secured in any fashion. Please do not run this server on an exposed network. Alexbox allows for remote code execution.