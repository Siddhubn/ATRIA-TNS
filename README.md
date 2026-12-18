# ATRIA TNS | Java Practice

**More Clarity at :** https://siddhubn.github.io/ATRIA-TNS/

Small Java exercises for learning programming fundamentals and object-oriented design. The examples cover control flow, classes, interfaces, collections, streams, exceptions, threads, and JDBC.

## Run locally

Install a JDK. The Eclipse project targets Java 8. From the repository root, run a standalone example:

```sh
cd atria-tns-java
mkdir -p out
javac -d out src/com/atria/day1/FirstProgram.java
java -cp out com.atria.day1.FirstProgram
```

The example prints `This is my first program.` Find other runnable examples under `atria-tns-java/src/` by looking for a `main` method. Run each by its declared package and class name. The JDBC examples additionally require a local MySQL test database and a JDBC driver.
