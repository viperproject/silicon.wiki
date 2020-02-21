**Changelog:**

- 28.9.2015: The latest Sbt version (0.13.9) seems to work with Java 8
- ~~Currently (4.3.2015),  Sbt still requires **Java 7**, it is not yet compatible with Java 8.~~


# Downloading and setting up Silicon #

General instructions (instructions for Linux can be found [here](https://bitbucket.org/viperproject/viper-linux-dev/)):

1. Check out the Silver & Silicon projects (`hg clone ...`)
2. Open the file `silicon/project/build.scala` and look at the last line (`lazy val silSrc = ...`). Does it correctly point to the Silver folder? If you locally change the paths in `build.scala`, exclude such changes from commits!
3. Download and install Z3 4.3.2 (https://github.com/Z3Prover/z3). 
4. Per default, Silicon assumes that Z3 (`z3` or `z3.exe`) is in the path. If the environment variable `Z3_EXE` is set, then Silicon will use the executable that it points to. As a third option, you can also specify the Z3 executable by passing `--z3Exe <path/to/z3>` as a command line option to Silicon.
5. Download Sbt (http://www.scala-sbt.org/), the build tool used to build Silicon and Silver. Installing Sbt simply means that there will be a script (`sbt.bat` on Windows) in your path that starts a JVM with the Sbt launcher (`sbt-launch.jar`) in its classpath.
6. Quite a bit of memory in required to run and compile Silver and Silicon. Have a look at the script that launches Sbt (e.g., `sbt.bat`) and ensure that the Java options are such that the JVM's maximal heap size is at least 2GiB (`-Xmx2048m`), and that the maximal stack size is at least 16MiB (`-Xss16m`).
7. Check if your setup is all right by running the test suite via `sbt test`. This will compile Silicon, run the test suite and analyse the results. Ideally, all tests succeed (green), modulo some which are (currently) ignored (yellow).

*Note:* Silicon assumes that default encoding used by JVM is UTF-8. Therefore, if you experience problems like crashing `sbt test`, try to set environment variable `JAVA_TOOL_OPTIONS` to `-Dfile.encoding=UTF8`.

# Running Silicon #

* Silicon comes with a batch file that you can use to run it on Windows: `silicon.bat [options] <file.sil>`
* OS-independently, you can also run Silicon via sbt, by running `sbt "run [options] <file.sil>"`. *Note:* The quotation marks around the arguments are necessary on Windows, they also appear to be necessary on Linux (I only tried with a standard Ubuntu 12.04 installation).
* You can also use `sbt test` and `sbt test-only` to run the whole test suite, respectively, individual tests. Read more in the section on [testing](#testing)

# Developing Silicon #

* General rule: create your own fork on Bitbucket and contribute via pull requests!
* You can develop Silicon using the editor or IDE of your choice.
** If you want to use IntelliJ IDEA, you can use the Sbt plugin `sbt-idea` to automatically create the IntelliJ project files from Silicon's build files. This is done by invoking `sbt gen-idea`.
** Similarly for Eclipse (do not skip parents, there is a subproject, but the parent project is also needed). Here, you need to invoke `sbt eclipse skip-parents=false`.
* Open the project in IntelliJ or import it in Eclipse
* Don't worry if there is a lot of red lights
* To debug in Eclipse, invoke sbt from the command line, create a test run configuration for the test, and then run from eclipse. I could not get it to run on it's own yet...
* **To do:** `-Dscalac.patmat.analysisBudget=off` if you want pattern matching analysis to succeed
* **To do:** Running out of PermGenSpace? `-XX:PermSize=128m -XX:MaxPermSize=512m -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled`. However, Sbt will always eventually run out of PermGenSpace. Supposed to disappear with Java 8?

# Testing #

Tests are run using Sbt's support for testing frameworks such as ScalaTest. You can run the whole test suite via `sbt test`, or you can run tests selectively via `sbt test-only -- -n <tag>`, where `<tag>` can be a relative test file path (more about that soon), or a file name with or without file extension. If you want to know more, you should start by looking at the sources of [SilSuite.scala](https://github.com/viperproject/silver/tree/master/src/main/scala/viper/silver/testing/SilSuite.scala).

If you want to pass arguments to Silicon when running tests via sbt, you **must** use `test-only` (`test` does not support additional arguments). For example, if you want to increase the verbosity of Silicon's output, run `test-only -- -n arithmetic.sil -Dsilicon:logLevel=debug`. The `-D` syntax is defined by ScalaTest, the prefix `silicon:` marks options that will be forwarded to Silicon, and `logLevel=debug` is passed to Silicon as `--logLevel debug`, which is the option format expected by Silicon.

Since Silicon depends on Silver, its testing scope consists of all Silver files that are in `Silver:src/test/resources` or in `Silicon:src/test/resources`. Per default, **none** of the tests in the scope are used. Only those located in subdirectories that are mentioned in [SiliconTests.scala](https://github.com/viperproject/silicon/tree/master/src/tip/src/test/scala/SiliconTests.scala) are considered.

Currently, nearly all test files are located in Silver's repository, that is, at `Silver:src/test/resources`. This is, because they are (or at least, should be) handleable by all Silver verifiers (or in general, all Silver tools). Thus, if you want to add a test case, the Silver repository is usually the right place it. This also holds for tests that illustrate a bug or another issue of Silicon! Ultimately, they should work in other verifiers as well. Silicon issues are currently located at `Silver:src/test/resources/all/issues/silicon`. Only if your test case is **really** Silicon-specific, for example, because it uses an extension of Silver that is specific to Silicon, or ... well, actually, there probably isn't a single good reason for adding tests to Silicon's repository.

## Run your own tests ##

Edit `Silicon:src/test/scala/SiliconTests.scala` and adapt `silTestDirectories` to include your custom test directory, e.g.,

```
private val silTestDirectories: Seq[String] = List("all/my")
```

Sbt test will now look for tests in the folder `Silver:/src/test/resources/all/my`.