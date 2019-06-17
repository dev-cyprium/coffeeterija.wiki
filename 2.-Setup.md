# Project setup
To make the project up and running clone the repository using git:
```bash
git clone git@github.com:dev-cyprium/coffeeterija.git
```

Once you've done that open it in Visual Studio and restore the packages. 

Make sure you have **postgres** installed on your system in order to use the database.
By default, project is configured to use user `postgres` with password `postgres` as the credentials for the DB server.

You'll also need a `secrets.json` file in the root of the `coffeterija.api`, and there you'll want to add your secret token:
```json
{
  "Encryption": {
    "key": "xxxxxxxxx"
  }
}
```

Also make sure to sync with the database using EF CLI:
```bash
dotnet ef database update
```
This will populate the database with table, index and relations data.

That's it! You're ready to launch the project now!