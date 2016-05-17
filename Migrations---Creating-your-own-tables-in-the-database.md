You can create your own tables in the spatialite database by defining migrations as .sql files and apply them through the MigrationManager.

## Steps:
1. Create a folder `assets` in `yourapp/src/main/`
2. Inside of `assets` you can create whatever folder structure you like. I.e. `migration`
3. Add the following somewhere in your code, i.e. your own database helper class:
        
        GeoDatabaseHelper dbInstance = GeoDatabaseHelper.getInstance(this);
        MigrationManager manager = new MigrationManager(this, dbInstance, "migration");
        manager.run();
Where `this` is your applications `Context` and `"migration"` refers to the folder you previously created. 

4. Add database migration files in your `/migration/` folder that have the format

   **YYYYMMDDhhmm_Your_migration_title.sql** (i.e. `201605171800_Add_activity_table.sql`)
   which could contain something like this:
   
        -- Create an activity table that keeps track of the mode of mobility used

        CREATE TABLE IF NOT EXISTS ActivityLabels(
            id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
            starttime INTEGER NOT NULL,
            endtime INTEGER NOT NULL,
            label TEXT NOT NULL,
        );

5. Test this on your development device first - don't forget to backup your database!