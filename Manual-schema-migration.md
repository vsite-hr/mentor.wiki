Due to PostgreSQL limitation of being unable to perform `ALTER TYPE ... ADD VALUE ...` inside transactions, some database migrations will fail when applied from Gradle build process. Usually, those migrations will be marked sa "MANUAL" in their names and needs to be handled separately:

1. Migrate up until the version before the one you need to apply manually. Assuming migration `V2__Unit_type_Series_MANUAL.sql` needs to be run manually, migrate up until `V1_1__TEST_Users_courses_and_lectures.sql`:
`./gradlew flywayMigrate -Dflyway.target=1.1`

1. Now open `V2__Unit_type_Series_MANUAL.sql` and copy/paste its content into pgAdmin Query Tool and perform that migration manually.

1. Comment out (prefix each line with `--`) content of `V2__Unit_type_Series_MANUAL.sql` and continue build

1. If there are more that one "manual" migrations needed, perform above steps for all of them

1. At the end, un-comment content of all manually performed migrations and repair `schema_version` by running:
`./gradlew flywayRepair`