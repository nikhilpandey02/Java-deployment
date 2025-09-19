maven -in built tool which used to 
jar - file which additonal files MANIFEST.MF  which store info additonal info about projetc.
war-file which deploy on server has all the things req to run web application it has manifiest,js,html,css servlets related files.

assembly language - it a language which is used to intertact which the particular hardware- bytecode in assembly language which understand by jvm.
dependencies- it file external jar file which is not a part of your source code and also not a part of standard library.

Maven Phases
Maven organizes the build process into phases. Each phase represents a different step of the build lifecycle.

📌 1. What is Maven?

Maven = A build automation tool for Java projects.

Helps in:
Managing dependencies (libraries/jars).
Building (compile, package, test).
Project structure.
Plugins (for reports, deployment, etc).

📌 2. What is Maven Site?

👉 Maven Site is a plugin that generates a website (HTML reports) for your project.
It collects information from your pom.xml and project code.
It creates a documentation website with details like:
Project info (dependencies, developers, licenses).
Javadoc (documentation of your code).
Test reports (JUnit, Surefire plugin).

Code style checks (Checkstyle, PMD, FindBugs).

✅ Basically, it’s like a project report card in website form.

****Classpath vs. Modulepath**
Before modules, building a Java project involved placing all project classes and jars on the CLASSPATH. This is the path where the compiler looks for all your class files.

With modules, you place your modules at a different location, called the MODULEPATH. This is the path where the compiler looks for all your modules.

**JLink**
JLink is a tool that allows us to create a custom Java Runtime Environment containing the minimal components necessary to run a specific Java module. 
This command line tool is part of the JDK, so you can run it by simply typing jlink from any command prompt that has the Java /bin directory on the path.\

**JUnit** is the main testing framework for Java. It provides tools for writing unit tests and automatically executing them. It has built-in support from Maven and IDEs like IntelliJ.

Tests find bugs in our application, but what finds bugs in our tests? **Code Coverage** is one tool for helping to evaluate your tests for problems.
It measures what percentage of your application is executed by unit tests. 
You can run tests for code coverage in IntelliJ by right-clicking on a test method or class and selecting Run With Coverage.

**Mockito** is a framework that can automatically generate mock objects. Mockito uses slightly different definitions for Mock and Spy than we saw earlier:
A Mockito Mock is an object that can programmatically implement any behavior from any of the test doubles we learned earlier. Mockito Mocks can be spies, dummies, stubs, or mocks.
A Mockito Spy can do everything a Mock can do, but it also inherits the behavior of the class it extends. 
Sometimes this construct is referred to as a partial mock, because it's part mock, part original class.
