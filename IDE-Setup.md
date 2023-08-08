Java 
----

Make sure Java 8 is installed on your desktop.

Installing Apache Maven 
-----------------------

<https://maven.apache.org/install.html>

Installing the JS decoder test framework project 
------------------------------------------------

### JS decoder test framework package

![package\_description](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/package_description.png)

2 directories :

-   lib : containing a java library which includes all the dependencies
    for the decoder test framework

-   lo-js-decoder-test-framework-samples : is the directory containing
    the Maven project to be imported into your IDE

### Installing the project in your favorite IDE 

The JS decoder test framework is provided as a Maven project (pom.xml
file) which can be imported in **IntelliJ IDEA (recommended)** or Eclipse IDEs.

For Eclipse IDE, the lastest compatible version with Java 8 is the 4.16 (2020-06) version.

### Install the utility library in Maven 

> :warning:**Note**
>
> In order to be used as a maven dependency, the jar provided with the
> js decoder test framework must be installed in the local maven
> repository. This is achieved by doing the following :

Open a Command window and run the following Maven command in the
directory containing the pom.xml file :

```script
mvn install:install-file -Dfile="<path-to-lo-js-decoder-test-framework-utils>" -DgroupId="com.orange.lo" -DartifactId="lo-js-decoder-test-framework-utils" -Dversion="3.0.1" -Dpackaging="jar"
```

Example :

```script
mvn install:install-file -Dfile="C:/projects/lo-js-decoder-sample/lib/lo-js-decoder-test-framework-utils-3.0.1-jar-with-dependencies.jar" -DgroupId="com.orange.lo" -DartifactId="lo-js-decoder-test-framework-utils" -Dversion="3.0.1" -Dpackaging="jar"
```

#### (Alternative) Install via IntelliJ IDEA
You can also add .jar file from /lib/ as a dependency in IntelliJ options: File > Project Structure > Modules > Plus Icon > Add a .jar file


This will result in the jar to be placed in the maven local repository
(i.e in your .m2\\respository directory for a Windows user).

### Run maven

Open a command window and run :

Example :

```script
cd "C:\projects\lo-js-decoder-sample\lo-js-decoder-test-framework-samples"
mvn clean install
```

The referenced libraries which are not provided (like the Lombok
library) are then automatically downloaded from the internet.

### Use the correct Java version
Make sure your IDE utilizes the correct Java SDK version (1.8.0).

In IntelliJ IDEA you can set it at: `File > Project Structure > Project > SDK`.



### Install the Lombok library (Eclipse only). 

In the command window, run :

Example :

```script
    cd "C:\Users\decoder\.m2\repository\org\projectlombok\lombok\1.18.20"
    java -jar lombok-1.18.20.jar
```

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/lombok.png)

To check if Lombok was installed properly, open the
FirstDecoderOutput.java file. The lombok annotations must have created
methods (equals, toString…​) in the class.

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/lombok_check.png)

If the methods are not present, try to clean your project or try to
reinstall Lombok.

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/project_clean.png)

== Sample tests

The JS decoder test framework includes several samples for binary or csv
payloads. The samples are executable JUnit tests which include
assertions in order to check the returned values (expected type and
value). The "MyFirstJsDecoderTest" class helps you to start coding your
first JS decoder.

javascript 
----------

You can create a js file in the src\\test\\resources\\javascript
directory for your code.
![test\_framework](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/test_framework.png)

Testing your javascript code 
----------------------------

JUnit tests are java classes present in the src/test/java directory
(com.orange.decoder.js package). Theses JUnit tests allow you to test
your javascript code with an example payload and check the output json
result. We strongly recommend to create one test class for each device
and one test method for each device payload.

**The sample tests can be run inside your ide.**

![run\_junit\_test](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/run_junit_test.png)

**or with the maven command : mvn test.**

![run\_mvn\_test](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/run_mvn_test.png)

The test results can be seen in the IDE console.

![junit\_test\_results](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/junit_test_results.png)

#### IntelliJ IDEA Errors
If you encounter some errors trying to run the tests (and you use IntelliJ), make sure to:
1. Enable the "use plugin registry" option `File > Settings -> Build, Execution, Deployment -> Build Tools -> Maven -> Use plugin registry`
2. Enable Annotation processing for Lombok `File > Settings > Build, Execution, Deployment > Compiler > Annotation Processors > Enable annotation processing`

Debugging your javascript code 
------------------------------

You may add "print" commands in your javascript. The "print" output will
be displayed in the IDE console.

![debugging\_javascript](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/debugging_javascript.png)

> :information_source:**Note**
>
> Do not forget to remove the "print" commands from your code after
> debugging.

Documenting the decoder output
------------------------------

If you are developing a decoder that will end up being "public", you can
create output pojos and add java annotations in your java test classes.
If you wish to have the decoder output documentation published on the
Orange online documentation, just provide the annotated classes to the
Orange Live Objects team. Hence, the documentated annotations will
appear in the Orange "Live Objects" online documentation.

Create an annotated pojo if you want to provide a documentation for each
output field. Nested objects in json must be declared as inner classes
in the main pojo class.
![pojo\_annotation](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/pojo_annotation.png)

In your Junit java test class, you can annotate each test method (one
test method per payload type).
![testClass\_annotation](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/testClass_annotation.png)

After being integrated by the Orange Live Object team, the output format
will be displayed in an html page.

Example :
![pojo\_annotation](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/output_html_doc.png)
