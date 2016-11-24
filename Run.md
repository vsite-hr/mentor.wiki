1. [Download && configure](Prerequisites) infrastructure and Mentor source code

1. Go to `<mentor>/src/main/dist/conf` and prepare configuration:

    1. Create real configuration files from templates by copying each *.template.* file to another one without .template in filename (`mentor.template.xml` becomes `mentor.xml` etc.)

    1. Check configuration options in all files (at least update path to war folder in `jetty.xml:82` to `src/main/dist/war`)

1. If you want to use test data copy content of `data.template` to your data folder.

1. `./gradlew build` (in case of errors during database migrations see [here](Manual-schema-migration))

1. `./gradlew run`

1. Test [REST API](REST-API) in browser

1. Enter `quit` in console to quit.