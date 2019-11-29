## How to load test with 10K providers and 5K relationships pre-initialized in the database
1. From the same EC2 directory where you run `eb init` and `eb create`, run `eb ssh <ENV_NAME>`.
2. Run `cd /var/app/current`.
3. Run `bundle exec rails db` with the password 'password' to get into the production PostgreSQL instance, where you can run SQL commands.
* If at any point Step 3 doesn't work, unfortunately you need to create another EB instance.
4. Copy the SQL script for initializing the database with 10K providers and 5K relationships from here: https://github.com/scalableinternetservices/whispr/blob/master/load_tests/database-setup/init-database.sql
5. Paste the SQL script into the PostgreSQL instance from Step 3 above. It should output "DO".
6. Leave the window with the PostgreSQL instance open.
7. Run the **latest** Tsung load testing script `load_tests/critical.xml` from another window as usual.
8. After the load test is finished, we need to clean up the database. Copy the SQL script from here: https://github.com/scalableinternetservices/whispr/blob/master/load_tests/database-setup/clear-database.sql
9. Paste the SQL script into the PostgreSQL instance. It should output "TRUNCATE TABLE".
10. To perform another load test, go to Step 4 above.