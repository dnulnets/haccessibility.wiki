# Logical System Architecture
The system consists of four main items:

1. The backend server, serving the REST and GQL API over HTTPS
2. The portal providing the the web application for management of the geographical items
3. The database holding all users and items
4. The administrative tool used for managing users and items from command line

![Solution overview](https://github.com/dnulnets/haccessibility/blob/master/doc/logical-system.png)

## GQL and REST API/Backend
The backend exposes an API that allows the client to authenticate and manage geographical items in the database. It can be accessed using GQL or REST and uses HTTPS for the application layer.

1. GQL API
2. REST API

The REST API is published as **https://<server>/api/<resource-pieces>** and the GQL API as **https://<server>/gql**.

## Web application/Static Web Server
The web application is a single page application that uses the REST API of the system. It can be accessed over HTTPS.

## Database
The database is a PostGIS database and handles all users and items.

## Administration tool
The administration tool is a command line interface that support management of items and users.
