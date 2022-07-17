JDWX\DNSQuery\Packet\Header
===============

DNS Packet Header class

This class handles parsing and constructing DNS Packet Headers as defined
by section 4.1.1 of RFC1035.

 DNS header format - RFC1035 section 4.1.1
 DNS header format - RFC4035 section 3.2

     0  1  2  3  4  5  6  7  8  9  0  1  2  3  4  5
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
   |                      ID                       |
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
   |QR|   Opcode  |AA|TC|RD|RA| Z|AD|CD|   rCode   |
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
   |                    QDCount                    |
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
   |                    ANCount                    |
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
   |                    NSCount                    |
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
   |                    ARCount                    |
   +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+


* Class name: Header
* Namespace: \JDWX\DNSQuery\Packet





Properties
----------


### id

    public  id





* Visibility: **public**


### qr

    public  qr





* Visibility: **public**


### opcode

    public  opcode





* Visibility: **public**


### aa

    public  aa





* Visibility: **public**


### tc

    public  tc





* Visibility: **public**


### rd

    public  rd





* Visibility: **public**


### ra

    public  ra





* Visibility: **public**


### zero

    public  zero





* Visibility: **public**


### ad

    public  ad





* Visibility: **public**


### cd

    public  cd





* Visibility: **public**


### rCode

    public  rCode





* Visibility: **public**


### qdCount

    public  qdCount





* Visibility: **public**


### anCount

    public  anCount





* Visibility: **public**


### nsCount

    public  nsCount





* Visibility: **public**


### arCount

    public  arCount





* Visibility: **public**


Methods
-------


### __construct

    mixed JDWX\DNSQuery\Packet\Header::__construct(string|\JDWX\DNSQuery\Packet\Packet|null source)

Constructor - builds a new Header object



* Visibility: **public**


#### Arguments
* source **string|[string](JDWX-DNSQuery-Packet-Packet)|null** - a Packet object, packed data in a string, or null for a default query packet



### __toString

    string JDWX\DNSQuery\Packet\Header::__toString()

Return the header as a string

The format used here is inspired by the output of the dig/drill command
line utility, but doesn't need to be an exact match.

* Visibility: **public**




### get

    string JDWX\DNSQuery\Packet\Header::get(\JDWX\DNSQuery\Packet\Packet packet)

returns a binary packed DNS Header, offsetting a Packet accordingly.



* Visibility: **public**


#### Arguments
* packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - Packet to offset



### pack

    string JDWX\DNSQuery\Packet\Header::pack()

returns a binary packed DNS Header



* Visibility: **public**




### set

    void JDWX\DNSQuery\Packet\Header::set(\JDWX\DNSQuery\Packet\Packet i_packet)

constructs a Header from a Packet object



* Visibility: **public**


#### Arguments
* i_packet **[JDWX\DNSQuery\Packet\Packet](JDWX-DNSQuery-Packet-Packet)** - Packet to use for source data



### setDefaultQuery

    void JDWX\DNSQuery\Packet\Header::setDefaultQuery()

Initialize header values to useful defaults for making a query.



* Visibility: **public**




### unpack

    void JDWX\DNSQuery\Packet\Header::unpack(string i_packedData)

Populate the header based on raw wire-format data.



* Visibility: **public**


#### Arguments
* i_packedData **string** - The raw wire-format data to unpack.


