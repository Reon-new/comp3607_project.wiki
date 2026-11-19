# How to Run

**Course:** COMP3607 – Object Oriented Programming II  
**Project:** BlueJ Telemetry Analytics Extension  
**Group:** 30

This guide explains how to build, install, and run the Group 30 BlueJ Telemetry Analytics Extension. The project uses Java, the BlueJ Extensions API, Maven, and JUnit 5.

> **Important:** The exact Java version and BlueJ extension directory depend on the BlueJ installation. The development setup documented for this project used BlueJ 6.0.1 with Java 21.0.6, but that is an environment-specific example. Use a Java version compatible with the BlueJ version installed on your computer and the project's Maven configuration.

## 1. Prerequisites

Install or have access to:

- **BlueJ** — required to load and run the extension.
- **A compatible JDK** — use the Java version required by the project's `pom.xml` and compatible with your BlueJ installation.
- **Apache Maven** — used to compile, test, and package the project.
- **Git** — used to clone the repository and retrieve the latest changes.
- **A Java IDE or editor** — for example, Visual Studio Code or IntelliJ IDEA.

Verify Java and Maven from a terminal:

```bash
java -version
mvn -version
git --version
```

If a command is not recognised, install the missing tool and reopen the terminal.

## 2. Obtain the project source

If you have not already cloned the group repository, use the repository URL supplied by your group:

```bash
git clone <GROUP-30-REPOSITORY-URL>
cd <REPOSITORY-FOLDER>
```

If you already have the repository locally, open a terminal in its root directory and update your local `main` branch:

```bash
git checkout main
git pull origin main
```

The project root should contain the Maven project file `pom.xml`.

## 3. Check the BlueJ API configuration

The extension compiles against the BlueJ Extensions API. The project configuration must reference the BlueJ library (`bluej.jar`) that corresponds to the installed BlueJ version.

On macOS, the library is inside the BlueJ application bundle. The exact internal location can vary between BlueJ packages. To locate it, you can search the installed application:

```bash
find /Applications/BlueJ.app -type f -name bluej.jar
```

Use the path that actually exists on your machine. Do not copy a path from another computer without checking it first.

The Maven configuration must also target a Java version compatible with the BlueJ runtime. If the project does not compile because of a Java-version mismatch or a missing BlueJ library, check the Java version and BlueJ dependency configuration in `pom.xml` before changing source code.

## 4. Run the automated tests

From the project root, run:

```bash
mvn clean test
```

Maven will clean previous build output, compile the project and run the JUnit test suite.

A successful run ends with:

```text
BUILD SUCCESS
```

Review the test summary for the number of tests, failures, and errors. If the build fails, read the first compilation or test error in the Maven output and resolve that issue before packaging the extension.

## 5. Build the extension JAR

After the tests pass, package the extension:

```bash
mvn clean package
```

A successful build ends with:

```text
BUILD SUCCESS
```

The development instructions for this repository recorded the output JAR as:

```text
target/comp3607_project-1.0-SNAPSHOT.jar
```

Check the actual `target` directory after packaging. If the artifact name differs, use the JAR produced by the current `pom.xml`.

## 6. Install the extension in BlueJ

1. Fully quit BlueJ before copying the new extension JAR.
2. Locate the BlueJ extension directory for your installation. On the documented macOS setup, the extension folder was inside the BlueJ application bundle and named `extensions2`.
3. Copy the packaged project JAR into that extension directory.
4. Start BlueJ again.

For the particular macOS installation documented during development, the command used was:

```bash
cp target/comp3607_project-1.0-SNAPSHOT.jar \
  /Applications/BlueJ.app/Contents/Java/extensions2/
```

**Do not assume this path is universal.** Some BlueJ installations use a different internal application-bundle layout or a user-level extension directory. If the path does not exist, inspect the installed BlueJ application and its extension documentation rather than creating an arbitrary folder.

If macOS reports a permission error when copying into the application bundle, use an extension directory supported by that BlueJ installation and your account's permissions. Avoid changing application permissions blindly.

## 7. Start a telemetry session in BlueJ

After restarting BlueJ:

1. Open a Java project in BlueJ.
2. Open or create a class in the project.
3. Make a small code edit and compile the class.
4. Run a constructor or method from the object bench or BlueJ interface.
5. If applicable, run a method that completes normally and another that produces an exception.
6. Continue working in the editor to generate interaction activity.
7. Close the project to trigger the configured project-close export behaviour.

The extension records only information available through the BlueJ API and its configured interaction sources. In particular, the invocation-finished callback reports an exceptional outcome but does not provide the exception type or message. It also does not provide general student-program console output.

## 8. Find the generated output

The extension is designed to produce two forms of output:

| Output | Expected location | Purpose |
|---|---|---|
| JSON telemetry | Relevant BlueJ project directory | Structured session metadata and timestamped event records |
| PDF report | Generated by the PDF reporting/export component alongside the project's telemetry workflow | Human-readable summary, metrics, charts, and activity information |

The JSON filename follows the documented form:

```text
telemetry-<session start>.json
```

The exporter is project-specific: it should export only the events associated with the relevant project. An empty session does not produce a telemetry file. The project-close and extension-termination paths are configured to trigger export.

The exact PDF filename and output path should be confirmed from the current implementation/configuration before relying on them in a demonstration.

## 9. Suggested functional smoke test

After installation, use a small BlueJ project to verify the main telemetry areas.

| Test activity | What to look for |
|---|---|
| Open a project | A project-open lifecycle event |
| Edit and compile a class | Class state and compilation activity |
| Compile code with a syntax error | A failed compile attempt and a classified error |
| Correct the error and compile | A successful compile attempt |
| Run a method successfully | A normal execution outcome |
| Run a method that throws an exception | An exceptional execution outcome |
| Stop a long-running method | A terminated execution outcome, if supported by the interaction |
| Work in the editor and pause | Interaction observations and active/idle analysis |
| Close the project | Project-close event and configured export behaviour |

The test should be performed with a simple project whose expected behaviour is known. Inspect the JSON and PDF outputs rather than relying only on console messages.

## 10. Troubleshooting

### Maven cannot find `bluej.jar`

- Confirm that BlueJ is installed.
- Locate the actual `bluej.jar` inside the installed BlueJ application.
- Check the BlueJ dependency path in `pom.xml`.
- Confirm that the dependency refers to the correct BlueJ version.

### Maven reports a Java version error

- Run `java -version` and `mvn -version`.
- Check the Java release configured in `pom.xml`.
- Ensure that the JDK used to build the extension is compatible with the Java runtime used by BlueJ.

### BlueJ does not load the extension

- Confirm that the JAR was built successfully.
- Confirm that the JAR was copied into a valid extension directory for that BlueJ installation.
- Fully quit and restart BlueJ after copying the JAR.
- Check that the JAR is the packaged extension artifact, not a test or source JAR.
- Review BlueJ's extension/debug output for loading errors.

### No JSON file appears

- Confirm that the session generated telemetry events.
- Close the project or terminate the extension so the configured export path can run.
- Check that the export location is the project directory you expected.
- Check the extension diagnostics for export errors.
- Remember that empty sessions are not exported.

### No PDF report appears

- Confirm that the PDF reporting/export path is enabled in the current build.
- Close the project or terminate the extension to trigger the configured report export.
- Check diagnostic output for PDF generation errors.
- Verify the actual configured PDF output path and filename in the current source.

### Tests pass locally but fail on another machine

- Check Java and Maven versions.
- Confirm the BlueJ dependency path is valid on that machine.
- Run `mvn clean test` from a fresh checkout.
- Avoid committing machine-specific absolute paths in project configuration unless the build explicitly requires them and the team has agreed on that setup.

## 11. Commands quick reference

Run these commands from the project root:

```bash
# Update the main branch
git checkout main
git pull origin main

# Run the JUnit test suite
mvn clean test

# Build the extension JAR
mvn clean package
```

---

**Related Wiki pages:** [Home](Home) · [Introduction](Introduction) · [API Reference](API-Reference) · [Design](Design) · [Testing and Evaluation](Testing-and-Evaluation)
