For development, we will work with local databases.

1. Install postgres
   * I used http://postgresapp.com/
2. Create a local database
   * In a terminal, type the following 

   ```sh
    $ psql
    # create database <name_of_database>
    ```
3. In your env terminal (from README) set your personal databaseURL

    ```sh
    (env) server % export DATABASE_URL="postgresql://localhost/<name_of_database>"
    ```

4. Migrate to update your db (make sure you have latest changes pulled from GH)

   ```sh
    (env) server % python manage.py db init
    (env) server % python manage.py db migrate
    (env) server % python manage.py db upgrade
    ```

