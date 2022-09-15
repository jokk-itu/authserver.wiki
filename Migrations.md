## Create new migration

Install the dotnet tool "ef".
Install it by the following command: dotnet tool install --global dotnet-ef

Now run the following command to add a new migration: dotnet ef migrations add NAME_OF_CHANGE

## Apply migrations to database

Run the following command: dotnet ef database update