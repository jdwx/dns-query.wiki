JDWX\DNSQuery\RR\LOC
===============

LOC Resource Record - RFC1876 section 2

+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|        VERSION        |         SIZE          |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|       HORIZ PRE       |       VERT PRE        |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   LATITUDE                    |
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   LONGITUDE                   |
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   ALTITUDE                    |
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+


* Class name: LOC
* Namespace: \JDWX\DNSQuery\RR
* Parent class: [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)



Constants
----------


### CONV_SEC

    const CONV_SEC = 1000





### CONV_MIN

    const CONV_MIN = 60000





### CONV_DEG

    const CONV_DEG = 3600000





### REFERENCE_ALT

    const REFERENCE_ALT = 10000000





### REFERENCE_LAT_LON

    const REFERENCE_LAT_LON = 2147483648





Properties
----------


### version

    public  version





* Visibility: **public**


### size

    public  size





* Visibility: **public**


### altitude

    public  altitude





* Visibility: **public**


### horizPrecision

    public  horizPrecision





* Visibility: **public**


### vertPrecision

    public mixed vertPrecision





* Visibility: **public**


### latitude

    public  latitude





* Visibility: **public**


### longitude

    public  longitude





* Visibility: **public**


### powerOfTen

    private  powerOfTen = [1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000]





* Visibility: **private**


### name

    public  name





* Visibility: **public**


### type

    public  type





* Visibility: **public**


### class

    public  class





* Visibility: **public**


### ttl

    public  ttl





* Visibility: **public**


### rdLength

    public  rdLength





* Visibility: **public**


### rdata

    public  rdata = ''





* Visibility: **public**


Methods
-------


### rrFromString

    bool JDWX\DNSQuery\RR\RR::rrFromString(string[] i_rData)

Parse the rdata portion from a standard DNS config line



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_rData **string[]** - a string split line of values for the rdata



### rrGet

    ?string JDWX\DNSQuery\RR\RR::rrGet(\JDWX\DNSQuery\Packet\Packet i_packet)

Returns the rdata portion of the RR, advancing the referenced
packet offset by the correct size.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - Packet to use for compressed names



### rrSet

    bool JDWX\DNSQuery\RR\RR::rrSet(\JDWX\DNSQuery\Packet\Packet i_packet)

Parse the rdata from the current position of the provided
Packet object, advancing the packet's internal offset accordingly.



* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - a Packet to parse the RR from



### rrToString

    string JDWX\DNSQuery\RR\RR::rrToString()

Return the rdata portion of the packet as a string.

This is *not* the same as the __toString() magic method, which
returns the whole RR.

* Visibility: **protected**
* This method is **abstract**.
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)




### convertDecimalToDMSH

    string JDWX\DNSQuery\RR\LOC::convertDecimalToDMSH(float data, string i_latLong)

convert lat/lng in decimal to deg/min/sec/hem



* Visibility: **private**


#### Arguments
* data **float** - the decimal value
* i_latLong **string** - either LAT or LNG so we can determine the HEM value



### convertDMSHToDecimal

    float JDWX\DNSQuery\RR\LOC::convertDMSHToDecimal(int deg, int min, float sec, string hem)

convert lat/lng in deg/min/sec/hem to decimal value



* Visibility: **private**


#### Arguments
* deg **int** - the degree value
* min **int** - the minutes value
* sec **float** - the seconds value
* hem **string** - the hemisphere (N/E/S/W)



### precisionSizeAtoN

    int JDWX\DNSQuery\RR\LOC::precisionSizeAtoN(string i_precision)

converts ascii size/precision X * 10**Y(cm) to 0xXY.

shamelessly stolen from RFC1876 Appendix A

* Visibility: **private**


#### Arguments
* i_precision **string** - the value to convert



### precisionSizeNtoA

    string JDWX\DNSQuery\RR\LOC::precisionSizeNtoA(int i_precision)

takes an XeY precision/size value, returns a string representation.

shamelessly stolen from RFC1876 Appendix A

* Visibility: **private**


#### Arguments
* i_precision **int** - the value to convert



### __construct

    mixed JDWX\DNSQuery\RR\RR::__construct(?\JDWX\DNSQuery\Packet\Packet i_packet, ?array i_rr)

Constructor - builds a new RR object



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_packet **?\JDWX\DNSQuery\Packet\Packet** - a Packet or null to create an empty object
* i_rr **?array** - an array with RR parse values or null to create an empty object



### fromString

    static JDWX\DNSQuery\RR\RR::fromString(string line)

parses a standard RR format lines, as defined by rfc1035 (kinda)

In our implementation, the domain *must* be specified- format must be

       <name> [<ttl>] [<class>] <type> <rdata>
or
       <name> [<class>] [<ttl>] <type> <rdata>

name, title, class and type are parsed by this function, rdata is passed
to the RR specific classes for parsing.

* Visibility: **public**
* This method is **static**.
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* line **string** - a standard DNS config line



### parse

    ?\JDWX\DNSQuery\RR\RR JDWX\DNSQuery\RR\RR::parse(\JDWX\DNSQuery\Packet\Packet packet)

parses a binary packet, and returns the appropriate RR object,
based on the RR type of the binary content.



* Visibility: **public**
* This method is **static**.
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - a Packet used for decompressing names



### __toString

    string JDWX\DNSQuery\RR\RR::__toString()

magic __toString() method to return the RR object as a string



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)




### asArray

    array JDWX\DNSQuery\RR\RR::asArray()

return the same data as __toString(), but as an array, so each value can be
used without having to parse the string.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)




### cleanString

    string JDWX\DNSQuery\RR\RR::cleanString(string i_data)

cleans up some RR data



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_data **string** - the text string to clean



### get

    string JDWX\DNSQuery\RR\RR::get(\JDWX\DNSQuery\Packet\Packet i_packet)

returns a binary packed DNS RR object



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - a Packet used for compressing names



### getPHPRData

    array JDWX\DNSQuery\RR\RR::getPHPRData()

Get the rdata in the format used by PHP's dns_get_record() function.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)




### getPHPRecord

    array JDWX\DNSQuery\RR\RR::getPHPRecord()

Get the whole record in the format used by PHP's dns_get_record() function.

See the caveats in getPHPRData() about RR-specific data.

* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)




### set

    bool JDWX\DNSQuery\RR\RR::set(\JDWX\DNSQuery\Packet\Packet i_packet, array i_rr)

builds a new RR object



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - (output) a Packet or null to create an empty object
* i_rr **array** - an array with RR parse values or null to create an empty object



### buildString

    string[] JDWX\DNSQuery\RR\RR::buildString(string[] i_chunks)

Build an array of strings from an array of chunks of text split by spaces.



* Visibility: **protected**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_chunks **string[]** - an array of chunks of text split by spaces



### formatString

    string JDWX\DNSQuery\RR\RR::formatString(string i_str)

return a formatted string; if a string has spaces in it, then return
it with double quotes around it, otherwise, return it as it was passed in.



* Visibility: **protected**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_str **string** - the string to format



### rrGetEx

    string JDWX\DNSQuery\RR\RR::rrGetEx(\JDWX\DNSQuery\Packet\Packet i_packet)

returns a binary packet DNS RR object and throws an
exception if it fails



* Visibility: **protected**
* This method is defined by [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)


#### Arguments
* i_packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - Packet to use for compressed names


