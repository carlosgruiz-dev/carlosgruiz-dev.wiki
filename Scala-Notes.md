## IntelliJ unable to compile my project

[Source](https://www.jetbrains.com/help/idea/troubleshoot-common-scala-issues.html#scala_compile_error)

In most cases your project JDK is not compatible with Scala or sbt version, try to change the Scala Compile Server SDK.

1. Press `Ctrl+Alt+S` to open **Settings/Preferences** dialog.
2. From the options on the left, select **Build, Execution, Deployment | Compiler | Scala | Scala Compiler Server**.
3. In **JVM SDK** field specify the appropriate SDK.

![Scala Compiler Options](images/scala_compiler_server.png)

We recommend that you switch to Java 8 SDK since the Scala version 2.12, and sbt versions 1.10 and later are not compatible with older Java SDK versions.

## Script Shebang (linux)

Use this lines on the top of a `.sh` file.

```bash
#!/bin/sh
exec scala "$0" "$@"
!#

// Some scala code

```

and set the file as executable.

```bash
$ chmod +x script.sh

$ ./script.sh

(and it would run)
```

## Giter8

[Giter8](http://www.foundweekends.org/giter8/) is a command line tool to generate files and directories from templates published on GitHub or any other git repository. It’s implemented in Scala and runs through the sbt launcher, but it can produce output for any purpose.

- [Giter8 Templates](https://github.com/foundweekends/giter8/wiki/giter8-templates)

