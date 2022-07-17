JDWX\DNSQuery\RR\TKEY
===============

TKEY Resource Record - RFC 2930 section 2

+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
/                   ALGORITHM                   /
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   INCEPTION                   |
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   EXPIRATION                  |
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   MODE                        |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   ERROR                       |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   KEY SIZE                    |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
/                   KEY DATA                    /
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   OTHER SIZE                  |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
/                   OTHER DATA                  /
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+


* Class name: TKEY
* Namespace: \JDWX\DNSQuery\RR
* Parent class: [JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)



Constants
----------


### TSIG_MODE_RES

    const TSIG_MODE_RES = 0





### TSIG_MODE_SERV_ASSIGN

    const TSIG_MODE_SERV_ASSIGN = 1





### TSIG_MODE_DH

    const TSIG_MODE_DH = 2





### TSIG_MODE_GSS_API

    const TSIG_MODE_GSS_API = 3





### TSIG_MODE_RESV_ASSIGN

    const TSIG_MODE_RESV_ASSIGN = 4





### TSIG_MODE_KEY_DELE

    const TSIG_MODE_KEY_DELE = 5





Properties
----------


### algorithm

    public  algorithm





* Visibility: **public**


### inception

    public  inception





* Visibility: **public**


### expiration

    public  expiration





* Visibility: **public**


### mode

    public mixed mode

var intTSIG Modes



* Visibility: **public**


### error

    public  error





* Visibility: **public**


### keySize

    public  keySize





* Visibility: **public**


### keyData

    public  keyData





* Visibility: **public**


### otherSize

    public  otherSize





* Visibility: **public**


### otherData

    public  otherData





* Visibility: **public**


### tsigModeIdToName

    public  tsigModeIdToName = [self::TSIG_MODE_RES => 'Reserved', self::TSIG_MODE_SERV_ASSIGN => 'Server Assignment', self::TSIG_MODE_DH => 'Diffie-Hellman', self::TSIG_MODE_GSS_API => 'GSS-API', self::TSIG_MODE_RESV_ASSIGN => 'Resolver Assignment', self::TSIG_MODE_KEY_DELE => 'Key Deletion']





* Visibility: **public**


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


