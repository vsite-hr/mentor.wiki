1. [Download && configure](https://github.com/vsite-hr/mentor/wiki/Prerequisites) infrastructure and Mentor source code

1. Go to `<mentor>/src/main/dist/conf` and prepare configuration:

    1. Create real configuration files from templates by copying each *.template.* file to another one without .template in filename (`mentor.template.xml` becomes `mentor.xml` etc.)

    1. Check configuration options in all files (at least update path to war folder in `jetty.xml:82` to `src/main/dist/war`)

1. `./gradlew run`

1. Test web services in browser:

    * `http://localhost:1800/api/ip`
    * `http://localhost:1800/api/status`

1. Enter `quit` in console to quit.