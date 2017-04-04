# Postgresql
Postgresql is needed to run the database locally. 
* Download from here: https://www.postgresql.org/download/
* Install postgresql 9.6+ with default settings. During setup a password is required use password in project file `/config/database.yml`
* asks for installation of component select postgressql 64bit
* Open _pgAdmin 4_
    1. in browser pane open Server/PostgreSQL 9.6/
    2. Right click on "Databases" node
    4. Create >> Database...
    5. in database field type name of database found in `/config/database.yml` (cosc490db)
    6. save
* run `rake db:migrate db:seed` to seed the newly created postgresql database
