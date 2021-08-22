We can share the same RDS DB instance for multiple databases and save some costs. Initially we had production and staging databases at separate DB instances and this page documents the steps to move the staging database from its DB instance to the production one.

1. Dump staging database:
   ```
   mysqldump -h <staging_host> \
     -u <staging_username>
     -p \
     --databases wordpress \
     --single-transaction \
     --compress \
     --order-by-primary > wordpress_staging.sql
   ```
2. If the desired database name to be created in the other DB instance is different than the original name (e.g. we had the WordPress databases named the same for both staging and production when they were in separate DB instances), we can edit the SQL file at the following lines:
   ```sql
   CREATE DATABASE /*!32312 IF NOT EXISTS*/ `wordpress_staging`
   USE `wordpress_staging`;
   ```
3. Import the database dump to production DB instance:
   ```
   mysql -h <production_host> \
     -u <production_username> \
     -p < wordpress_staging.sql
   ```
   (You might need proper privileges for the user to run the import.)
4. Connect to the production MySQL console and create a user with proper privileges to access the database:
   ```
   mysql> CREATE USER 'admin_staging'@'%' IDENTIFIED BY '<password>`;
   mysql> GRANT ALL PRIVILEGES ON wordpress_staging.* TO 'admin_staging'@'%';
   mysql> FLUSH PRIVILEGES;
   ```
5. Now in the application we can update the database config to point to the new one.