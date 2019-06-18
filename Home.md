# Welcome to the coffeeterija documentation!

You can find details on the decisions used in the project, and why they were made.
Also some inquiry about the general project structure and the general idea.

Coffeeterija is a project born out of an idea on my first year of studying, where we had to create a plain HTML/CSS Web page. They idea was that you make a site for a cafe that sells coffees from all over the world.

Authorization is being handled by the **JWT** system, via the routes:
 - `POST /api/authorization/login`
 - `POST /api/authorization/register`

Then, for authorized requests, you need to add a `Authorization` header with the raw payload token as it's value:
```json
{
   "Authorization": "xxx.yyy.zzz"
}
```

## The solution structure
The solution includes several projects with encapsulated functionalities:
 
 - **coffeterija** POCO definitions for EF, code first
 - **coffeterija.api** The Web Server project for the public/private API
 - **coffeterija.application** The business logic for this domain
 - **coffeterija.cli** For testing in the Console / CLI tasks
 - **coffeterija.dataaccess** For the database context
 - **coffeterija.efcommands** Concrete implementation of the ICommands for Entity Framework

![Project Structure](https://raw.githubusercontent.com/dev-cyprium/coffeeterija/master/Wiki/ProjectStucture.png)

## Thee database structure
This project uses PostgreSQL as it's driving database engine. The database looks like this:
![Database Diagram](https://raw.githubusercontent.com/dev-cyprium/coffeeterija/master/Wiki/DbSchema.png)

## The technology stack
This platform was coded in the following environment: 
 - MacOS Mojave
 - Visual Studio for Mac

And with the following technologies: 
 - .NET Core ( C# )
 - .git
 - Postgres SQL
