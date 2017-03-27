The most important part of the back-end is seeding the database.

1. Install an SQL program. We used PostgreSQL but SQLite3, MySQL, any of those will do.

2. Globally install the sequelize client, ```npm install -g sequelize-cli```

3. Lastly, run the seeding script, ``` npm run db:setup ```

So easy.  The folder ```migrations``` includes the scripts that initially set up the seeder database. The ```seeders``` folder contains the seed data.

With the database seeded, we can discuss the routes.

The routes are split up into two sections. Those responsible for fetching and adding resource data and those responsible for fetching and adding user data. An additional file, ```authRoutes.js``` includes all the routes to and from github needed for authentication.





