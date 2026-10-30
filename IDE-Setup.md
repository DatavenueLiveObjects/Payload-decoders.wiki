Prerequisites
-------------

Install **JDK 17** and **Apache Maven 3**. A JRE alone is not sufficient:
Maven needs the Java compiler. See the [Maven installation guide](https://maven.apache.org/install.html).

Check your terminal configuration:

```shell
java -version
mvn -version
```

Both commands must report Java 17, and Maven must report a 3.x version.
If Maven reports another Java version, set `JAVA_HOME` to your JDK 17
installation and update `PATH`. The IDE's Java configuration is separate
from the terminal's configuration.

Node.js and npm are needed only for the separate
[preliminary acceptance checks](https://github.com/DatavenueLiveObjects/Payload-decoders/wiki/Guidelines-for-script-development#preliminary-acceptance-testing),
not for the Maven/JUnit tests below.

Installing the JS decoder test framework project 
------------------------------------------------

### JS decoder test framework package

![package\_description](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/package_description.png)

The repository includes:

-   lib : containing a java library which includes all the dependencies
    for the decoder test framework

-   lo-js-decoder-test-framework-samples : is the directory containing
    the Maven project to be imported into your IDE

-   decoder-preliminary-acceptance : a separate Node.js tool for checking
    JavaScript syntax and development requirements.

Download and extract the repository, or clone it:

```shell
git clone https://github.com/DatavenueLiveObjects/Payload-decoders.git
cd Payload-decoders
```

### Installing the project in your favorite IDE 

The JS decoder test framework is provided as a Maven project (pom.xml
file) which can be imported in **IntelliJ IDEA (recommended)** or Eclipse IDEs.

Use an IDE version that supports Java 17. An IDE is optional: the complete
sample suite can be run from a terminal.

### Install the utility library in Maven 

The utility JAR is supplied in `lib/`. Install it into the local Maven
repository before building the samples. **Run this command from the
`Payload-decoders` repository root**, not from the samples directory:

```shell
mvn install:install-file -Dfile="lib/lo-js-decoder-test-framework-utils-3.0.2-jar-with-dependencies.jar" -DgroupId=com.orange.lo -DartifactId=lo-js-decoder-test-framework-utils -Dversion=3.0.2 -Dpackaging=jar
```

Expect `BUILD SUCCESS`. To run the command from any other directory,
replace `-Dfile` with the JAR's absolute path, quoted if it contains spaces.

The local Maven repository defaults to `~/.m2/repository`
(`%USERPROFILE%\.m2\repository` on Windows), unless overridden in Maven
settings. The JAR filename, installation coordinates, and utility
dependency in `lo-js-decoder-test-framework-samples/pom.xml` must all use
**3.0.2**.

Adding a JAR through IntelliJ's module settings does **not** install it into
Maven's local repository and does not replace this step.

### Run all four sample decoders

From the repository root:

```shell
cd lo-js-decoder-test-framework-samples
mvn clean test
```

The referenced libraries which are not provided (like the Lombok
library) are automatically downloaded from your configured Maven
repositories. No Live Objects account, device, or API key is needed to run
the sample tests.

The suite contains four test classes:

| Example | Java test class | JavaScript file | Tests |
|---------|-----------------|-----------------|------:|
| First decoder/template | `FirstJsDecoderTest` | `example1/firstDecoder.js` | 3 |
| Binary decoding | `BinaryDecoderTest` | `example2/binaryDecoder.js` | 3 |
| Whole-message decoding | `DecoderWithWholeMessageTest` | `example3/decoderWithWholeMessage.js` | 3 |
| Split decoding | `SplitTest` | `example4/splitDecoder.js` | 10 |

JavaScript paths are relative to `src/test/resources/javascript/`.
Each class includes a script check, a profiling test, and one or more
decoding tests. The first example is a template that returns a fixed
value; replace its placeholder payload when developing your own decoder.

For the unmodified samples, expect:

```text
Tests run: 19, Failures: 0, Errors: 0, Skipped: 0
...
BUILD SUCCESS
```

All four classes must be present in the results. The last class printed in
the console is not the only class that ran. Per-class text and XML reports
are written to `target/surefire-reports/`; for example, open
`com.orange.lo.decoder.js.example4.SplitTest.txt` to confirm that all 10
split-decoder tests ran.

To run one example, use the class name from the table:

```shell
mvn -Dtest=SplitTest test
```

For a clean build that also packages the project, run `mvn clean verify`.

### Configure Java and Lombok in your IDE

In IntelliJ IDEA, open `lo-js-decoder-test-framework-samples/pom.xml` as a
Maven project and synchronize/reload it after installing the utility JAR.

Set **File > Project Structure > Project > SDK** to JDK 17. Also check
**Settings > Build, Execution, Deployment > Build Tools > Maven > Runner >
JRE**: Maven must run with JDK 17, or the project JDK if that is set to 17.
Check the Maven importer's JDK as well if importing fails.

If Lombok-generated getters or logging fields are unresolved, check
**Settings > Build, Execution, Deployment > Compiler > Annotation
Processors > Enable annotation processing** and ensure Lombok support is
available for your IntelliJ version. See the
[official Lombok IntelliJ instructions](https://projectlombok.org/setup/intellij).

For Eclipse, follow the
[official Lombok Eclipse installation instructions](https://projectlombok.org/setup/eclipse)
and use JDK 17 for the imported Maven project. After Maven has downloaded
the dependencies, the version declared in the sample POM can be installed
into Eclipse with:

```shell
java -jar "/absolute/path/to/your/local/maven/repository/org/projectlombok/lombok/1.18.20/lombok-1.18.20.jar"
```

Select your Eclipse installation in the installer and restart the IDE.

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/lombok.png)

To check if Lombok was installed properly, open the
FirstDecoderOutput.java file. The lombok annotations must have created
methods (equals, toString…​) in the class.

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/lombok_check.png)

If the methods are not present, try to clean your project or try to
reinstall Lombok.

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/project_clean.png)

### Sample test sources

The JS decoder test framework includes the four samples listed above.
The samples are executable JUnit tests which include
assertions in order to check the returned values (expected type and
value). The `FirstJsDecoderTest` class helps you to start coding your
first JS decoder.

javascript 
----------

You can create a js file in the src\\test\\resources\\javascript
directory for your code.
![test\_framework](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/test_framework.png)

Testing your javascript code 
----------------------------

JUnit tests are Java classes present in the `src/test/java` directory
(under the `com.orange.lo.decoder.js` package). These JUnit tests allow you to test
your javascript code with an example payload and check the output json
result. We strongly recommend to create one test class for each device
and one test method for each device payload.

**The sample tests can be run inside your ide.**

![run\_junit\_test](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/run_junit_test.png)

**or with the maven command : mvn test.**

![run\_mvn\_test](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/run_mvn_test.png)

The test results can be seen in the IDE console.

![junit\_test\_results](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/junit_test_results.png)

### Troubleshooting

| Symptom | What to check |
|---------|---------------|
| The specified JAR file does not exist | Run the install command from the repository root, or supply an absolute `-Dfile` path. |
| Cannot resolve `com.orange.lo:lo-js-decoder-test-framework-utils` | Install the bundled JAR as version `3.0.2`; check that the POM requests `3.0.2` and the IDE uses the same local Maven repository as the terminal. |
| `invalid target release: 17`, or a class-file-version error | Check `mvn -version` and the IDE's Maven runner JDK; both must use JDK 17. |
| Generated getters or `log` are missing | Check Lombok setup and annotation processing, then reload the Maven project. |
| Dependencies cannot be downloaded behind a corporate proxy | Configure the proxy or mirror in `~/.m2/settings.xml` (Windows: `%USERPROFILE%\.m2\settings.xml`). If HTTPS fails with a certificate error, use your organization's approved CA certificates in the truststore of the JDK running Maven; do not disable certificate validation. |
| Tests fail | Read the first failure and the reports in `target/surefire-reports/`. Do not treat skipped tests or a partial IDE run as a complete sample-suite pass. |

The screenshots in this guide are illustrative; use the
Java and dependency versions in the current README and POM rather than
versions shown in older screenshots.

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
