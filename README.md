# Codename One Project

This is a multi-module Maven project for a Codename One app.
You can write the app in Java and/or Kotlin, and build for Android, iOS, desktop, and web.

## Getting Started

You selected a Java template. Start here:
https://shannah.github.io/cn1-maven-archetypes/cn1app-archetype-tutorial/getting-started.html

## Build Requirements

- JDK 17 or newer to run Maven and the simulator (JDK 17 source/target level; verified with JDK 21).
- Maven 3.8+ (the `mvnw` wrapper files are not usable as checked in; use a system `mvn`).
- `codename1.languageLevel=5` is intentionally kept: the current Codename One Java 17 archetype still generates it, and Java 17 is selected via `codename1.arg.java.version` and `common/pom.xml`.
- Root and platform wrapper poms stay at the generated Java 8 level; only `common` compiles app code at 17.
- `codename1.arg.java.version=17` in `common/codenameone_settings.properties` routes cloud builds (Android, iOS, JavaScript, desktop) to the Java 17 build server.
- Local Android builds with Gradle 8 reuse `JAVA_HOME`; set `JAVA17_HOME` only if Maven runs on an older JVM.
- Run `mvn -pl common package` (use `xvfb-run -a` on headless Linux) to compile, run bytecode-compliance and CSS steps, and test.

## VS Code Users

Open the project folder in VS Code and make sure Java + Maven extensions are installed.

## Help and Support

- Codename One website: https://www.codenameone.com
- Codename One GitHub: https://github.com/codenameone/CodenameOne
