# How to Run

This page takes you from a fresh computer to seeing telemetry events appear while you use BlueJ. Commands are shown for macOS; the Windows and Linux differences are noted in each step.

## Requirements

| Requirement | Version | Why |
|---|---|---|
| BlueJ | 6.0.1 | The host application. BlueJ 6.0.1 runs on Java 21 |
| JDK | 21 or newer | To compile the project (the build targets Java 21) |
| Maven | 3.9 or newer | Builds, tests and packages the project |
| Git | any recent version | To clone the repository |

Check what you already have:

```
java -version
mvn -v
git --version
```

Each command should print a version number. If one prints `command not found`, install it first (on macOS with Homebrew: `brew install maven git`, and `brew install --cask temurin@21` for the JDK).

## Step 1. Clone the repository

```
git clone https://github.com/Reon-new/comp3607_project.git
cd comp3607_project
```

## Step 2. Register BlueJ's jar with Maven (one time per computer)

The plugin is compiled against BlueJ's own `bluej.jar`, which is not published on Maven Central. Install it into your local Maven repository once.

macOS:

```
mvn install:install-file -Dfile=/Applications/BlueJ.app/Contents/Java/bluej.jar -DgroupId=org.bluej -DartifactId=bluej -Dversion=6.0.1 -Dpackaging=jar
```

Windows and Linux: `bluej.jar` is normally in the `lib` folder of the BlueJ installation (search your computer for `bluej.jar` if it is not there). Use that path after `-Dfile=`.

The command should finish with `BUILD SUCCESS`. Run it from any folder that does not contain a `pom.xml` (for example your home folder).

## Step 3. Run the tests

From the project folder:

```
mvn clean test
```

All tests should pass. The end of the output looks like this (the total includes the whole team's tests):

```
[INFO] Tests run: 33, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Warnings that mention `threadchecker.Tag` come from BlueJ's jar and can be ignored.

## Step 4. Build the extension

```
mvn clean package
```

This creates `target/comp3607_project-1.0-SNAPSHOT.jar`. The jar's manifest names the extension entry class, so BlueJ knows where to start.

## Step 5. Install the extension into BlueJ

1. **Quit BlueJ completely** (on macOS press Cmd+Q; closing the window is not enough).
2. Copy the jar into BlueJ's `extensions2` folder, which sits next to `bluej.jar`.

macOS:

```
cp target/comp3607_project-1.0-SNAPSHOT.jar /Applications/BlueJ.app/Contents/Java/extensions2/
```

Windows and Linux: copy the jar into the `extensions2` folder inside the `lib` folder of the BlueJ installation. If the command line is refused permission, copy the file with the file manager instead.

## Step 6. Check that the extension is loaded

1. Start BlueJ.
2. Open **BlueJ → About BlueJ** (on Windows and Linux: **Help → About BlueJ**). The line **Debug log file** shows where BlueJ writes its log, and **Open Folder** takes you there. On macOS the file is `~/Library/Preferences/org.bluej/bluej-debuglog.txt`.
3. Read the telemetry lines from that file.

macOS and Linux:

```
grep Telemetry ~/Library/Preferences/org.bluej/bluej-debuglog.txt
```

(on Linux use the path shown in the About window). Windows:

```
findstr Telemetry "<path shown in the About window>"
```

You should see this line:

```
[Telemetry] extension started
```

## Step 7. Generate sample events

This session produces every event type. It takes about two minutes.

1. In BlueJ choose **Project → New Project…** and name it `exectest`. The log shows `PROJECT_OPENED`.
2. Click **New Class…**, name it `Calc`, open it, replace its contents with the code below, close the editor and click **Compile**.

```java
public class Calc {
    public int add(int a, int b) {
        return a + b;
    }

    public int divide(int a, int b) {
        return a / b;
    }

    public void spin() {
        while (true) {
        }
    }

    public static void greet() {
        System.out.println("Hello from Calc");
    }

    public static void main(String[] args) {
        System.out.println("main ran");
    }
}
```

3. Right-click the **Calc** class and choose `new Calc()`, then OK. An object (`calc1`) appears on the object bench.
4. Right-click the object and run `add(2, 3)`.
5. Right-click the object and run `divide(4, 0)`. BlueJ shows an exception window; close it.
6. Right-click the **Calc** class and run `void greet()`.
7. Right-click the **Calc** class and run `void main(String[] args)`, entering `{}` as the argument.
8. Create a new object with `new Calc()`, right-click it and run `spin()`. It never finishes. Right-click the striped bar at the bottom right of the BlueJ window and choose **Reset Machine**.
9. Choose **Project → Close**.

Read the log again with the command from Step 6. You should see lines like these (timestamps shortened here):

```
[Telemetry] PROJECT_OPENED project=exectest
[Telemetry] CLASS_CREATED project=exectest class=Calc
[Telemetry] EXECUTION_COMPLETED kind=CONSTRUCTOR target=Calc.<init> project=exectest object=null method=null params=0 result=bluej.extensions2.BObject
[Telemetry] EXECUTION_COMPLETED kind=INSTANCE_METHOD target=Calc.add project=exectest object=calc1 method=add params=2 result=java.lang.Integer
[Telemetry] EXECUTION_EXCEPTION kind=INSTANCE_METHOD target=Calc project=exectest object=calc1 method=null params=2
[Telemetry] EXECUTION_COMPLETED kind=STATIC_METHOD target=Calc.greet project=exectest object=null method=greet params=0
[Telemetry] EXECUTION_COMPLETED kind=MAIN_METHOD target=Calc.main project=exectest object=null method=main params=1
[Telemetry] EXECUTION_TERMINATED kind=INSTANCE_METHOD target=Calc project=exectest object=calc1 method=null params=0
[Telemetry] PROJECT_CLOSED project=exectest
```

To see the other lifecycle events, create a class `Dog`, edit and compile it, edit it again, rename it to `Cat` with right-click → **Rename…**, then remove it with right-click → **Remove**. The log shows `CLASS_CREATED`, `CLASS_MODIFIED`, `CLASS_RENAMED` (with `detail=Dog`) and `CLASS_DELETED`.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Maven says it cannot find `org.bluej:bluej:6.0.1` | Step 2 was not done on this computer | Run the `install:install-file` command from Step 2 |
| Build fails with an "invalid target release" message | JDK older than 21 | Install JDK 21 or newer and check `java -version` and `mvn -v` |
| No `[Telemetry]` lines in the log | BlueJ was not fully restarted, or the jar is in the wrong folder | Quit BlueJ completely, check the jar is in `extensions2` next to `bluej.jar`, and start BlueJ again |
| The log is empty or very short | You are reading an old log | Check the path in **About BlueJ**; clear the file and repeat the session |
| `Operation not permitted` or `Permission denied` when copying the jar | The command line has no permission to write into the BlueJ folder | Copy the jar using the file manager |
| `class state event failed: Project ... is closed` appears at start-up | BlueJ sends a class event while a project is still opening | Harmless: it is caught and logged, and the plugin carries on |
