### Ant (Another Neat Tool)
- Originally part of Tomcat, released as a standalone product in 2000
- Replaced the 'Make' build automation tool
- Uses `build.xml` as its core config file, steps in the process are called "targets"
- Ivy is the sub-project for dependency management
- Very flexible, but huge, hard to read XML files and a lack of conventions make onboarding a challenge

### Maven
- Provides pre-defined commands, unlike the more custom Ant
- Focuses on the WHAT, not the HOW
- `pom.xml` (project object model) is the core config file, steps in the process are called "phases"
- All the work is done by plugins
- Easier to use, but less flexible than Ant

### Gradle
- Best of both worlds; customizability + plugins + conventions
- `build.gradle` is the core config file, written in groovy, steps in the process are called "tasks"