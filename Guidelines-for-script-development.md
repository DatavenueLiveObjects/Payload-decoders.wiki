Javascript development
----------------------

### Javascript version 

The javascript version must be compliant with **ECMA Script 5 (ES5)**.

### Javascript syntax requirements and limitations

To comply with ES5 standard, the standalone js file and other limitations, please make sure to follow these rules:

 -   before sending your script to the Live Objects team for
     checking/provisioning, remove any `print` or `console.log`
     commands that you might have inserted in your code

 -   do not use global variables (except for constant values) in your script - it could lead to
     unexpected behaviour in multi-threading.

-    always put semicolon `;` at the end of line

 -   do not use ~~`const`~~, ~~`let`~~ keywords, instead use `var` (ES5)

 -   do not use recursive functions

 -   for comments in your javascript code, use multiline `/* */` instead of singleline ~~`//`~~

 -   do not use any dependencies to other files (~~`require()`~~, ~~`import`~~). Include your dependencies (if any) inline

 -   in your IDE, you can install a tool to perform javascript code
     analysis (example : [Sonarlint
     plugin](https://www.sonarlint.org/)).

### The entry function
The entry function must meet the following criteria:
- function expression declared as a `var` variable
- accepted variable names are `decode`, `decodeAndSplit` (in case of split decoders)
- one or two accepted function arguments: `function(encoded)` or `function(encoded, dataMessage)` (for the decoders parsing the message metadata) or just `function(dataMessage)` in case of split decoders
- the `encoded` argument is of type `string` and includes the bytes to be parsed and decoded
- the optional (not optional for split dec.) `dataMessage` argument is of type `string` and includes the JSON body of the whole LiveObjects message with metadata
- implement `try..catch` block (the function must return an error and never throw exception)
- a classic `decode` function **returns a stringified JSON object**
- a split `decodeAndSplit` function returns its messages using
  `JsSplitUtils.stringify(...)`; see [Using a Split decoder](#using-a-split-decoder)

The following examples illustrate well coded entry functions:

```js
var decode = function(encoded) {
  try {
    return JSON.stringify({ payload: encoded });
  } catch(e) {
    return JSON.stringify({ error: String(e) });
  }
};

```

```js
var decode = function(encoded, dataMessage) {
	try {
		var dataMessageObject = JSON.parse(dataMessage);
		var decoded;
		switch (dataMessageObject.metadata.network.lora.port) {
		case 1:
			decoded = "decodedPort1";
			break;
		case 2:
			decoded = "decodedPort2";
			break;
		case 3:
			decoded = "decodedPort3";
			break;
		default:
			decoded = "decodedPort";
		}
		return JSON.stringify({
			"field1" : decoded
		});
	} catch (e) {
		return JSON.stringify({ error: String(e) });
	}
};
```

### Preliminary acceptance testing
Before sending your decoder to Orange for provisioning **you should perform the preliminary acceptance checks**.
Install a supported Node.js LTS release and npm. These are separate from
the Java/JUnit decoding tests: Node.js runs the checking tool, but decoder
scripts must still comply with ES5.

From the `Payload-decoders` repository root:

```bash
cd decoder-preliminary-acceptance
npm install
node main.js -f "../lo-js-decoder-test-framework-samples/src/test/resources/javascript/example1/firstDecoder.js"
```

Replace the example path with your decoder's path. Paths are relative to
the `decoder-preliminary-acceptance` directory; keep the quotes if the path
contains spaces. Run the command from this directory because the tool
loads `.eslintrc.js` and `help.js` from the current working directory.

The tool checks for a `try..catch` entry function and runs ESLint for syntax
and ES5 compatibility. Read the console output and resolve reported errors;
warnings also need review. The current tool does **not reliably return a
nonzero exit status for failed checks**, so exit status alone is not proof
that a script passed. `npm test` is a placeholder, not the acceptance
command.

The first-decoder template reports an unused `encoded` argument warning
because it returns a fixed value. Other samples can also have lint
findings: for example, `example2/binaryDecoder.js` currently reports a
redeclared `longitude` variable. A passing JUnit suite does not mean the
separate static checks are clean.

For a standalone, single-argument `decode(encoded)` function, the optional
payload argument performs an additional runtime/return-format check:

```bash
node main.js -f "/absolute/path/to/yourDecoder.js" -l "0127520a5a0213244567bdded154ffff07"
```

Use an input appropriate to your decoder (hexadecimal without `0x` for
hex-based decoders, or a CSV string for CSV decoders). This check does not
assert the decoded field values. It cannot replace the JUnit tests, which
provide the Live Objects helpers and assertions.

Do not use the Node.js payload check for decoders that need
`BinaryDecoder`, `CsvDecoder`, `JsonUtils`, or other framework helpers, for
whole-message decoders, or for split decoders. Use the corresponding
Java/JUnit examples instead. The Node.js tool does not reproduce the
framework's runtime environment, and its payload mode does not correctly
validate split-decoder output.

#### Auto-fix errors after preliminary acceptance testing
Some eslint errors can be fixed automatically.
```
[...]
  104:5   error  'errors' is not defined               no-undef
  105:5   error  Unexpected object shorthand property  es5/no-shorthand-properties
  105:5   error  'warnings' is not defined             no-undef

✖ 31 problems (31 errors, 0 warnings)
  18 errors and 0 warnings potentially fixable with the `--fix` option.
```
If you see such a message, you can fix the potentially fixable errors and warnings by:
```bash
npx eslint "/absolute/path/to/yourDecoder.js" --fix
```

Run this from `decoder-preliminary-acceptance`, review the changes, and
rerun both the preliminary checks and your JUnit tests.

### Javascript file naming convention

**Please follow the naming convention, using CamelCase notation :**

    sensorName<Public>V<decoder version major>_<decoder version revision>.js

&lt;Public&gt; : optional; must be used if your decoder is aimed at
being used by all the Live Objects users.

**example.**

    classAirPublicV1_0.js

### Using Live Objects decoding library

**The javascript script to be developed will contain 3 steps :**

- a description of each frame format to be decoded
- a call to a binary or csv decoding library
- a formatting output data step

A decoding library has been developed by Orange for the Live Objects
configurable binary and csv decoding feature. This library is named
lo-js-decoder-test-framework-utils-&lt;library
version&gt;-jar-with-dependencies.jar and is provided in the framework
package in the "lib" directory.

It is recommended to call this library in your javascript if you need
binary or csv decoding. It will greatly reduce your javascript code,
ease the decoder development and ensure homogeneous development.

#### Calling the Live Objects binary decoder

**example.**

```javascript
var decode = function(encoded) {
	try {	
                var dsl = 'short temperature; ushort pressure_value;';             
	        var decoded = JSON.parse(BinaryDecoder.decode(dsl, encoded));
		return JSON.stringify(decoded);
	} catch (e) {
		return "{\"error\":\"decoding failed\"}";
	}
}; 
```

Detailed description (the entry-function declaration below is a fragment):

```text
var decode = function(encoded) {
```
-   your javascript function. In this example, the main function
    definition which must have a parameter containing the payload to be
    decoded (named encoded here). The result of the function is set in a
    "decode" variable.

```javascript
var dsl = 'short temperature; ushort pressure_value;';
```
-   prepare the binary payload format description. More information :
    [Live Objects developer
    manual](https://liveobjects.orange-business.com/doc/html/home/-/lo_manual/data_transformation/adoc/data_decoding.html#DEC_BINARY)

```javascript
var decoded = JSON.parse(BinaryDecoder.decode(dsl, encoded));
```
-   Decode the input using the Live Objects binary decoder, then parse
    its JSON string into a JavaScript object. Calling `JSON.stringify`
    directly on the library's string result would double-encode it.

-   the decoded result can be post-processed or stringyfied and returned.

#### Calling the Live Objects csv decoder

-   Prepare the column definition

```javascript
function prepareColumns() {
    var columns = new Array();
    columns.push({
        name : 'fieldName1',
        type : 'STRING'
    });
    columns.push({
        name : 'fieldName2',
        type : 'NUMERIC'
    });
    return columns;
}
```

-   Set the options and call the Live Objects csv decoder

```javascript
function decodeAndParse(columns, encoded) {
    var options = {'columnSeparator': ','}; 
    return JSON.parse(CsvDecoder.decode(columns, options, encoded)); 
}
```

Call these helpers from your entry function:

```javascript
var decode = function(encoded) {
    try {
        var decoded = decodeAndParse(prepareColumns(), encoded);
        return JSON.stringify(decoded);
    } catch (e) {
        return JSON.stringify({ error: String(e) });
    }
};
```

For example, `sensor,12.5` supplies a string followed by a numeric value.

Default values for the CSV options:

```javascript
    var options = {"useHeader": false,
            "columnSeparator": ',',
            "lineFeedSeparator":'\n',
            "quoteChar":'"',
            "useEscapeChar":false,
            "escapeChar":'\\',
            "nullValue":'',
            "skipWhiteSpace":false};
```

> :information_source:**Note**
>
> `BinaryDecoderTest` demonstrates binary-library usage. The current four
> samples do not include a dedicated CSV test class; add assertions for
> your own CSV payloads.

#### Using the data message during the decoding

Decoding sometimes requires to have access to fields in the datamessage.

**example1.**

    In LpWa, the binary payload might be different according to the lora port, which is not present in the payload, but is present in the data message's metadata.

**example : the "myEncoding" script.**

```javascript
    var decode = function(encoded, dataMessage) {

    try {
        var dataMessageObject = JSON.parse(dataMessage);

        var decoded;

        switch(dataMessageObject.metadata.network.lora.port) {
        case 1:
           decoded = "decodedPort1";
           break;
        case 2:
            decoded = "decodedPort2";
            break;
        case 3:
            decoded = "decodedPort3";
            break;
         default:
            decoded = "decodedPort";
        }
        return JSON.stringify({
            "field1" : decoded
        });
    } catch (e) {
        return "{\"error\":\"decoding failed\"}";
    }
};
```

Then, the incoming data message

```json
        {
   "metadata": {
      "source": "urn:lora:70B3D59BA0000000",
      "connector": "lora",
      "encoding": "myEncoding",
      "network": {
         "lora": {
            "signalLevel": 5,
            "rssi": -95,
            "sf": 7,
            "port": 2,
            "snr": 2.75,
            "devEUI": "70B3D59BA0000000"
         }
      }
   },
   "streamId": "urn:lora:70B3D59BA0000000!uplink",
   "created": "2017-11-26T14:55:09.048Z",
    "model": "lora_v0",
   "value": {
      "payload": "0001fe"
   },
   "timestamp": "2017-11-26T14:55:08.767Z"
}
```

will become after decoding

```json
        {
   "metadata": {
      "source": "urn:lora:70B3D59BA0000000",
      "connector": "lora",
      "encoding": "myEncoding",
      "network": {
         "lora": {
            "signalLevel": 5,
            "rssi": -95,
            "sf": 7,
            "port": 2,
            "snr": 2.75,
            "devEUI": "70B3D59BA0000000"
         }
      }
   },
   "streamId": "urn:lora:70B3D59BA0000000!uplink",
   "created": "2017-11-26T14:55:09.048Z",
    "model": "lora_v0",
   "value": {
      "payload": "0001fe",
      "field1":"decodedPort2"
   },
   "timestamp": "2017-11-26T14:55:08.767Z"
}
```

**example2.**

    In LpWa, the sending of the message might be delayed to respect the "duty cycle". In this case, the payload may contain the delay in seconds. In order to get the timestamp of the measure, the delay must be substracted from the data message timestamp.

#### Using a Split decoder

If your device sends several measures in a single data message, you can use a « split decoder ». It is a special type of javascript decoder (available since June 2021) that enables you to « split » the original data message into several data messages (typically one per measure). Each resulting data message will then follow the usual [data processing path](https://liveobjects.orange-business.com/doc/html/home/-/lo_manual/data_transformation/adoc/data_transformation.html).

**example : simple split script, with a static output containing two elements.**

```javascript
var decodeAndSplit = function(dataMessage) {
  try {
  return JsSplitUtils.stringify([
  {
  model: 'model-after-decoding-1',
  streamId: 'streamId-after-decoding-1',
  timestamp: '2021-03-10T20:00:00.000Z',
  value: {
  key11: 'value11',
  key12: 'value12'
  }
  },
  {
  model: 'model-after-decoding-2',
  streamId: 'streamId-after-decoding-2',
  timestamp: '2021-03-10T19:00:00.000Z',
  value: {
  key21: 'value21',
  key22: 'value22'
  }
  }
  ]);
  } catch(e) {
  return JsSplitUtils.toErrorString(e);
  }
};
```
The entry function must be named `decodeAndSplit`. It receives the whole
data message as a JSON string.

`JsSplitUtils.stringify` serializes an array of measures with their
associated model, streamId, and timestamp. Use `JsSplitUtils.toErrorString`
in the error path, as in `example4/splitDecoder.js`.

The first element becomes a message with split rank `0`; the second
becomes a message with split rank `1`.

Use `SplitTest` for a complete executable example with payload assertions.

The following incoming data message:

```json
{
  "metadata": {
  "source": "urn:lora:70B3D59BA0000000",
  "connector": "lora",
  "encoding": "mySplitEncoding",
  "network": {
  "lora": {
  "signalLevel": 5,
  "rssi": -95,
  "sf": 7,
  "port": 2,
  "snr": 2.75,
  "devEUI": "70B3D59BA0000000"
  }
  }
  },
  "streamId": "urn:lora:70B3D59BA0000000!uplink",
  "created": "2021-03-10T20:00:09.048Z",
  "model": "lora_v0",
  "value": {
  "payload": "0001fe"
  },
  "timestamp": "2021-03-10T20:00:08.767Z"
}
```

will be split into the two following data messages after decoding:

message with « split rank » 0:

```json
{
  "metadata": {
  "source": "urn:lora:70B3D59BA0000000",
  "connector": "lora",
  "encoding": "mySplitEncoding",
  "network": {
  "lora": {
  "signalLevel": 5,
  "rssi": -95,
  "sf": 7,
  "port": 2,
  "snr": 2.75,
  "devEUI": "70B3D59BA0000000"
  }
  },
  "transformation": {
  "decoder": {
  "split": {
  "rank": 0
  }
  }
  }
  },
  "streamId": "streamId-after-decoding-1",
  "created": "2021-03-10T20:00:09.048Z",
  "model": "model-after-decoding-1",
  "value": {
  "payload": "0001fe",
  "key11": "value11",
  "key12": "value12"
  },
  "timestamp": "2021-03-10T20:00:00.000Z"
}
```

A split rank is added in the metadata.

If present in the decoding output, the streamId, model and timestamp override the original ones.

The value of the decoding output is merged with the original one.

message with « split rank » 1:

```json
{
  "metadata": {
  "source": "urn:lora:70B3D59BA0000000",
  "connector": "lora",
  "encoding": "mySplitEncoding",
  "transformation": {
  "decoder": {
  "split": {
  "rank": 1
  }
  }
  }
  },
  "streamId": "streamId-after-decoding-2",
  "created": "2021-03-10T20:00:09.048Z",
  "model": "model-after-decoding-2",
  "value": {
  "payload": "0001fe",
  "key21": "value21",
  "key22": "value22"
  },
  "timestamp": "2021-03-10T19:00:00.000Z"
}
```

The `network` section is removed from the metadata for every message with a
split rank greater than 0.

Output data format 
------------------

The data is decoded into a json object. In the document, we will use the
terms “property”, “propertyName” and “propertyValue”

    {
      // The name/value pair together is a "property".
      "propertyName": "propertyValue"
    }

### References

The main reference for the json output naming is the OneM2M TS-0023
document (see
[oneM2M Release 3 specifications](https://www.onem2m.org/technical/published-specifications/release-3)).
If the module/sensor is not present in the OneM2M TS 0023 document, you
can propose a new naming, based on the general naming recommendations.

### Naming

-   property names in English.

-   choose meaningful property names : ex: "temperature" should be
    preferred to "temp"

-   use camelCase notation ex: currentTemperature should be preferred to
    current-temperature or current\_temperature

-   Units : use international symbols or abbreviations rather than
    full word. Ex: "V" instead of volts or Volts, "s" instead of
    "second" or "seconds" Ref.
    [www.britannica.com/science/International-System-of-Units](https://www.britannica.com/science/International-System-of-Units)

-   avoid reserved javascript keywords for property names
    [www.w3schools.com/js/js\_reserved.asp](https://www.w3schools.com/js/js_reserved.asp)

### Date

-   date/timeformat : iso 8601, UTC format. Ex: "2017-04-22T06:00:00Z"

### Location

-   location format : for a gps location provided by the device, use the
    following format :

<!-- -->

    "location" : {"lat":48.1234, "lon" : 122.3456, "alt":100, "accuracy":1000, "provider":"device-gps"}

The fields alt, accuracy and provider are optional. Latitude and
longitude must be expressed as floats (decimal fractions of degrees).
This location format is important for geographic indexation/search in
Elasticsearch.

### Numbers

-   Return numeric measurements as JSON numbers, not quoted strings.
    JavaScript has one `Number` type; `JSON.stringify` serializes `23.0`
    as `23`. Do not rely on a trailing `.0` to distinguish integers and
    floating-point values in the serialized output.

-   for long numbers (higher than 2^53 -1), string values should be used, instead
    of numerical values. As long numbers might be rounded unaccurately due to javascript
    limitations, they should be handled as string values.
    One disavantage = Elastic Search can't aggregate indexed string data.

-   separate values and units. Ex:
    {"currentTemperature":{"value":25.4, "unit":"°C"}}. This will be
    useful for any calculation (average, sum…) performed on the
    indexed data.

-   avoid repeating the same field several times. For instance, if the
    output contains a current temperature, average temperature and max
    temperature with the same °C unit, create just one output for unit.

### Arrays

When several measures are sent in one message, use an array of objects
for the measures. The name of the array will be plural.

Example :
```json
{
    "temperature": {
        "unit": "°C",
        "currentTemperatures": [{"value": 22.2}]
    }
}
```

### Proposed list of fields name (examples) 

-   "messageType": for the field identifying the payload type
    (frame type)

-   battery level

```json
{
    "battery": {
        "level": {
            "unit": "%",
            "value": 90
        }
    }
}
```
-   battery voltage

```json
{
    "battery": {
        "voltage": {
            "unit": "V",
            "value": 3.6
        }
    }
}
```

-   battery status

```json
{
    "battery": {
        "lowBattery": false
    }
}
```
-   temperature

```json
{
    "temperature": {
        "unit": "°C",
        "currentTemperature": {
          "value": 21.2
        },
        "averageTemperature": {
          "value": 23.2
        },
        "maxTemperature": {
          "value": 23.2
            }
        }
      }
```
-   humidity

```json
{
    "humidity": {
        "relativeHumidity": {
          "value": 34.34,
          "unit": "%"
            }
        }
      }
```
-   "timestamp": "2017-11-09T16:07:52.000Z" for the date/time when
    measure was performed by the device.

-   "hardware" for hardware version

-   "firmware" for firmware version

Unit testing and output documentation 
-------------------------------------

### Unit test class

A java unit test class must be developed additionally to the script
code. This class is used for automatic non-regression testing. It will
ensure that the payload decoding works properly and the output field
values are consistent with what is expected as the decoding result. If
the decoder script has multiple frame formats, please make sure you have
one test method for each payload type, in the unit test class. Each test
method will run the decoder on a test payload. The test payload can be
taken from the device documentation or from "real" payloads sent by a
"real" device connected to the Live Object platform.

> :information_source:**Note**
>
> In order to help following the good practices, an automatic check of
> the javascript code is available. Just add the test below to your java
> test class, extending `com.orange.lo.decoder.js.TestBase` and importing
> `org.junit.Test` and
> `com.orange.lo.decoder.js.exception.JsDecodingException`:
>
>```java
>     @Test
>     public void should_check_script() throws JsDecodingException {
>         checkScript("example2/binaryDecoder");
>     }
> ```

The script path is relative to `src/test/resources/javascript/` and omits
the `.js` extension. This framework check and the separate Node.js
preliminary acceptance checks complement your decoding assertions; neither
replaces them.

### Efficiency metrics – profiling
Add a profiling test for each decoder. In a class extending `TestBase`
and using Lombok's `@Slf4j`, the binary example is:

```java
    @Test
    public void should_profile() throws JsDecodingException {
        String input = "0127520a5a0213244567bdded154ffff07";
        log.info("result: {}", profile("example2/binaryDecoder", input, null));
    }
```
For the whole-data-message decoders or split decoders please see the examples, as the profiling tests look a little different.

Results of the metrics can be found in console log after running unit tests:

```
result: ProfilingScore(name=example2/binaryDecoder, compilation=0.13480848078570368, execution=0.3980905119045361, objectCount=0.27835051546391754, properties=0.32280701754385965)
```

It is important that the results do not exceed 1.0 for any of the complexity criteria (compilation, execution, objectCount, properties). Otherwise, please try to optimize the code in order to reduce complexity.

The sample profiling tests log the scores; they do not assert these
thresholds. Review the scores in the console output as well as the JUnit
pass/fail result.


### Output documentation 

The output documentation (i.e : documenting each field in the output
json) is written inside java classes (pojo) corresponding to the output
json structure. The output documentation is written as java annotations
in the pojo classes and the java unit test class. See [this
chapter](https://github.com/DatavenueLiveObjects/Payload-decoders/wiki/IDE-Setup#documenting-the-decoder-output) for more info.

### Naming conventions 

**Unit test java file.**

- package name : 

```text
com.orange.lo.decoder.js.<device manufacturer name>.<device name>.v<decoder major version>_<decoder revision version>
```
example : com.orange.lo.decoder.js.pyrescom.classair.v1_0

- java file name : deviceNameTest.java

**Pojo files :**

- package name : 

```text
com.orange.lo.decoder.js.<device manufacturer name>.<device name>.v<decoder major version>_<decoder  revision>.pojo
```

example :
```text
com.orange.lo.decoder.js.pyrescom.classair.v1_0.pojo
```
- java file name : 

```text
<deviceName><frameTypeName>.java
```

examples :
<br>
ClassAirPeriodic.java <br>
ClassAirConfiguration.java