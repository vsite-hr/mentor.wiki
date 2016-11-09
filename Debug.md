Due to Eclipse/Buildship still [lacking support](https://bugs.eclipse.org/bugs/show_bug.cgi?id=471730) for native debugging of Gradle projects, some wizardry have to be performed to debug Mentor inside Eclipse.

1. [Download](http://www.eclipse.org/) and install Eclipse

1. [Download && configure](https://github.com/vsite-hr/mentor/wiki/Prerequisites) infrastructure and Mentor source code

1. Copy `<mentor>/src/main/dist/conf` to `<mentor>/conf` and prepare configuration:

    1. Create real configuration files from templates by copying each *.template.* file to another one without .template in filename (`mentor.template.xml` becomes `mentor.xml` etc.)

    1. Check configuration options in all files (at least update path to war folder in `jetty.xml:82` to `src/main/dist/war`)

1. If Buildship is allready installed then skip this step.

    1. In Eclipse "Help -> Eclipse Marketplace -> Find -> Buildship"  (if installed, check if update is needed)

    1. Restart Eclipse

1. Import project into Eclipse via "File -> Import -> Gradle -> Gradle Project"

1. Create debug configuration in Eclipse:

    1. In Package Explorer view select `src/main/java/hr/vsite/mentor/MentorCmd.java` and go to "Run -> Debug configurations..."

    1. Select "Java application" and in toolbar click first icon from the left - "New launch configuration"

    1. Select tab "Classpath", click on item "User Entries" and click button "Advanced..."

    1. Select "Add Folders", click Ok and pick `conf` folder from project root (created in 1st step)

1. Start debugging by clicking on "Debug" button