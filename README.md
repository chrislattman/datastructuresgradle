# Data Structures Gradle Project

This project is a Java-only version of [DataStructures](https://github.com/chrislattman/DataStructures) that uses [Gradle](https://gradle.org/), a modern build automation tool for Java projects. It supercedes [Apache Maven](https://maven.apache.org/).

Gradle makes the software build lifecycle less error-prone. Dependency management is simplified since it uses the [Maven Central Repository](https://repo.maven.apache.org/maven2/), the de facto repository for Java projects, comparable to PyPI for Python projects and npm for JavaScript projects. It uses either Kotlin (modern) or Groovy (legacy) as its domain specific language (DSL) for configuring project settings. This project uses Kotlin for the DSL.

A Gradle project has the following structure, starting from the root folder:

- A `settings.gradle[.kts]` and `gradle.properties` file, which define high-level settings like project name etc.
- A `gradlew` and `gradlew.bat` file, for running Gradle commands on either Unix or Windows computers
- A `gradle` folder, which includes a copy of Gradle so users can build the project without having Gradle installed
- Usually either an `app` or `lib` folder, depending on the type of project it is. It contains:
    - A `build.gradle[.kts]` file, which defines the project tasks, dependencies, etc.
    - A `src` folder, which includes source code (in `main/`) and test code (in `test/`)
    - A `build` folder, which includes generated files (compiled code, documentation, coverage reports, `.jar` files, etc.)
        - This folder is excluded from source control

Gradle commands defined by this project:

- `./gradlew compileJava` compiles the source code into the `lib/build` folder
- `./gradlew compileTestJava` runs `./gradlew compileJava` and compiles the test code into the `lib/build` folder, but doesn't run unit tests
- `./gradlew test` runs `./gradlew compileTestJava` and runs all unit tests, and produces a [JaCoCo](https://www.jacoco.org/jacoco/index.html) code coverage report in `lib/build`
- `./gradlew build` runs `./gradlew test` and if all tests pass, creates a `.jar` file of the project in the `lib/build` folder
- `./gradlew publishToMavenLocal` runs `./gradlew build` and installs the created `.jar` file in `~/.m2/repository/`, which is where all Gradle dependencies get installed
- `./gradlew javadoc` generates Javadoc documentation of the source code
- `./gradlew clean` deletes the `lib/build` folder
- `./gradlew dependencyUpdates` updates all dependency version numbers in `build.gradle[.kts]`
- `./gradlew :lib:dependencies --configuration runtimeClasspath` outputs the dependency tree of the project, excluding test (dev) dependencies
