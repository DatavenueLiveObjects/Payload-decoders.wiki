Getting started
---------------

This guide covers the JavaScript decoder test framework **3.0.2**, using
**JDK 17** and **Maven 3**. Java 17 is the framework's runtime and build
requirement; decoder scripts must still comply with **ECMAScript 5 (ES5)**.

1. Follow [IDE Setup](https://github.com/DatavenueLiveObjects/Payload-decoders/wiki/IDE-Setup)
   to install the bundled utility JAR and run all four sample decoders.
   The unmodified suite contains **19 tests**.
2. Read the [script development guidelines](https://github.com/DatavenueLiveObjects/Payload-decoders/wiki/Guidelines-for-script-development)
   to develop and check your own decoder.
3. Follow [Check and provision your script in Live Objects](https://github.com/DatavenueLiveObjects/Payload-decoders/wiki/Check-and-provision-your-script-in-Live-Objects)
   when it is ready for acceptance.

The [repository README](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/README.md)
and [sample POM](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/lo-js-decoder-test-framework-samples/pom.xml)
contain the current installation coordinates and build settings.

Data message decoding
---------------------

The data messages sent to the Live Objects platform by the IoT devices
can be encoded in a customer specific format. For instance, the payload
may be a string containing an hexadecimal value or a csv value. The Live
Objects data decoding feature enables the customer to provision his own
decoding grammar. On receiving the encoded message, the Live Objects
platform will use this grammar to decode the payload into plain text
json fields and record the json into the store service. The stored
message will then be searchable with the advanced search service.

![decoding message](  https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/decoding_message.png  )


>:information_source: **Note**
>
> The decoding process is applied only to UPLINK data messages.

Encoded data message requirements
---------------------------------------------

In order to use the [decoding](https://liveobjects.orange-business.com/doc/html/home/-/lo_manual/data_transformation/adoc/data_decoding.html#DEC) capability of Live Objects, a DataMessage must contain additional `value.payload` and `metadata.encoding` fields:

```json
{
    "value": {
        "payload": "000003F5000000DD"
    },
    "metadata": {
        "encoding": "my_js_decoder_v1.0"
    }
}
```
| Field             | Description                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------|
| value.payload     | (Mandatory). Payload to decode. *Must be a string.* Usually a hex formatted string. |
| metadata.encoding | (Mandatory). Decoder name, that should match the 'encoding' name of the decoder that can process this message.              |

>:information_source: **Note**
>
> If the `value.payload` field is undefined or holds an object or an array (non-primitive type), the decoding service won't work properly.
> If the payload contains a complex or nested data type it has to be stringified beforehand.

When to use scripted decoders (js decoders) ? 
---------------------------------------------


>:heavy_exclamation_mark: **Important**
>
> Live Objects configurable (binary, csv) decoders should be used as
> often as possible because they are lighter than scriptable decoders,
> easier to manage and to test. 
<a href="https://liveobjects.orange-business.com/doc/html/home/-/lo_manual/data_transformation/adoc/data_decoding.html#DEC" target="_blank">More info on Live Objects configurable decoders</a>

However, some IoT devices send payloads which are too complex to be
decoded with the configurable binary or csv Live Objects decoders. In
this case, Orange partners can develop a scripted (javascript) decoder
which will be validated by Orange during the provisioning process.

Complex payload use cases include :

**payloads with several different frame formats and complex rules.**

    example :
    A tracker device sends 2 distinct csv payloads:

    * Format1
    Now,110721 16:40,V,12,56Km/h,97%,https://www.google.fr/maps/@22.513015,114.057235
    * Format2
    353358017784062,Now,22.535888,114.063034,080310161834,A,9,27,30,179,0,15,8890,1346,,0000

    When decoding the payload, if the first field is equal to "Now", a decoder specific to format 1 should be used. Otherwise, a decoder specific to format 2 should be used.

**need to extract data from a field or split a field between value and
unit.**

    example :
    The device sends a string "https://www.google.fr/maps/@22.513015,114.057235" and the decoder needs to extract the latitude and the longitude values from this string.
    The device sends "56Km/h". During decoding, the string value will be split between the speed value (56) and the speed unit (Km/h).

**lookup tables needed during decoding.**

    example :
    The device sends custom-encoded fields (Orange Button for instance). A lookup table embedded in the decoder is needed when decoding the field.

    123456789012345;OBTN;GGRRCC;2;xx;0;S;E;3E7;3E7;
    For instance, the decoder will include a lookup table which will be used to decode the "S" value (7th field in the payload) into 56%, the actual value.

**split decoding.**

<a href="https://liveobjects.orange-business.com/doc/html/home/-/lo_manual/data_transformation/adoc/data_decoding.html#_split_decoding" target="_blank">For further details, please see the LiveObjects manual.</a>

    example :
    If your device sends several measures in a single data message, you can use a « split decoder ». It is a special type of javascript decoder that enables you to « split » the original data message into several data messages (typically one per measure).
    Each resulting data message will then follow the usual data processing path.

Why a javascript test framework? 
--------------------------------

Javascript code can be developed and tested using a simple text editor
and a web browser. So why use this framework ?

The Live Objects team intends to provide its customers with decoders for
hundreds of distinct IoT devices.\
 This framework helps to ensure homogeneous development, unit testing
and output documentation for all the decoders.

**homogeneous development.**

    Use the Live Objects binary/csv library to avoid developing your own binary/csv parser.

**unit testing.**

    Standard java unit test classes for non-regression testing (decoding and output format).

**output documentation.**

    Standard java annotation to create the documentation for each output field.

Development/test process
------------------------

![development\_process](https://github.com/DatavenueLiveObjects/Payload-decoders/blob/master/documentation/images/development_process.png)

The JS decoder developments are usually based on the device
documentation, which should include payload examples.
