# Logical System Architecture
The system consists of five main items:

1. The backend server, serving the REST and GQL API over HTTPS.
2. The portal providing the the single page web application for management of the geographical items.
3. The transient event handler that converts external events into geographical items.
3. The database where all the users and geographical items are stored.
4. The administrative tool used for managing users and items from command line

![Solution overview](https://github.com/dnulnets/haccessibility/blob/master/doc/logical-system.png)

## graphQL and REST API/Backend
The backend exposes an API that allows the client to authenticate and manage geographical items in the database. It can be accessed using graphQL or REST and uses HTTPS as transport. The web portal uses the REST API for backend access.

The REST API is published as **https://<server>/api/<resource-pieces>** and the GQL API as **https://<server>/gql**.

## Web application/Static Web Server
The web application is a single page application that uses the REST API of the system. It can be accessed over HTTPS and can be run on mobile phones. it does however require access to the GPS on the device.

## Transient Event Handler
The transient event handler subscribes to different topics on the MQTT-broker and translates them into transient geographical items in the database. It is usually different external event sources, such as snow fall, elevators, doors, street sanding and plowing on each topic. For each type of event it has different plugins to handle the translation from the event to a geographical item in the database.

## Database
The database is a PostGIS database and stores all geographical items and users.

## Administration tool
The administration tool is a command line interface that support management of items and users.
