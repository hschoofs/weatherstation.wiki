#how to set it up
-install raspbian on your raspberry pi
-install postgresql (https://www.postgresql.org/download/linux/debian/)
-set up your database (create new database, set ip to listen to in pg_hba.config file)
-install psycopg2 and flask
-in routes.py:  -check if urlfix matches your ip
				-check if database connection informations are correct
-run routes.py 