1. Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk) (JDK, not JRE)

1. Install [PostgreSQL](https://www.postgresql.org/) and optionally [pgAdmin](https://www.pgadmin.org/)

1. Create database (connect to PostgreSQL using pgAdmin, select database `postgres` and open _Tools -> Query tool_):

   ```
   CREATE DATABASE mentor
     WITH OWNER = postgres
          ENCODING = 'UTF8'
          TABLESPACE = pg_default
          TEMPLATE = 'template0'
          LC_COLLATE = 'C'
          LC_CTYPE = 'C'
          CONNECTION LIMIT = -1;
   ```

1. Create database user (select password other than _secret_ :) ):

   ```
   CREATE ROLE mentor LOGIN
     PASSWORD 'secret'
     NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;
   ```
1. Windows users only:: 
		- Select databse `mentor` and open _Tools -> Query tool_
   ```
	CREATE COLLATION pg_catalog."hr_HR" (
		LC_COLLATE = 'Croatian_Croatia.1250',
		LC_CTYPE = 'Croatian_Croatia.1250'
	);
   ```
   
1. Install [Git](https://git-scm.com/) (possible alternative on Windows: [TortoiseGit](https://tortoisegit.org/))

1. `git clone https://github.com/vsite-hr/mentor.git`


1. `cd mentor`

1. Create gradle.properties from given template with locale-specific configuration