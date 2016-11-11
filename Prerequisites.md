1. Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk) (JDK, not JRE)

1. Install [PostgreSQL](https://www.postgresql.org/) and optionally [pgAdmin](https://www.pgadmin.org/)

1. Create database (connect to PostgreSQL using pgAdmin, select database `postgres` and open _Tools -> Query tool_):

   ```
   CREATE DATABASE mentor
     WITH OWNER = postgres
          ENCODING = 'UTF8'
          TABLESPACE = pg_default
          LC_COLLATE = 'en_US.UTF-8'
          LC_CTYPE = 'en_US.UTF-8'
          CONNECTION LIMIT = -1;
   ```

1. Create database user (select password other than _secret_ :) ):

   ```
   CREATE ROLE mentor LOGIN
     PASSWORD 'secret'
     NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;
   ```

1. Install [Git](https://git-scm.com/) (possible alternative on Windows: [TortoiseGit](https://tortoisegit.org/))

1. `git clone git@github.com:vsite-hr/mentor.git` or 'git clone https://github.com/vsite-hr/mentor.git'


1. `cd mentor`

1. Create gradle.properties from given template with locale-specific configuration