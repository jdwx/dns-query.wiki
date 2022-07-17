JDWX\DNSQuery\Updater
===============

The main dynamic DNS updater class.

This class provides functions to handle all defined dynamic DNS update
requests as defined by RFC 2136.

This is separate from the Resolver class. While the underlying
protocol is the same, the functionality is completely different.

Generally, query (recursive) lookups are done against a caching server, while
update requests are done against authoritative servers.


* Class name: Updater
* Namespace: \JDWX\DNSQuery
* Parent class: [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)



Constants
----------


### VERSION

    const VERSION = '2.0.0'





### RESOLV_CONF

    const RESOLV_CONF = '/etc/resolv.conf'





Properties
----------


### packet

    private  packet





* Visibility: **private**


### authSignature

    protected  authSignature = null





* Visibility: **protected**


### dnsPort

    protected  dnsPort = 53





* Visibility: **protected**


### dnssec

    protected  dnssec = false





* Visibility: **protected**


### dnssecADFlag

    protected  dnssecADFlag = false





* Visibility: **protected**


### dnssecCDFlag

    protected  dnssecCDFlag = false





* Visibility: **protected**


### dnssecPayloadSize

    protected  dnssecPayloadSize = 4000





* Visibility: **protected**


### domain

    protected  domain = ''





* Visibility: **protected**


### lastException

    protected  lastException = null





* Visibility: **protected**


### lastExceptionList

    protected  lastExceptionList = []





* Visibility: **protected**


### localAddress

    protected  localAddress = ''





* Visibility: **protected**


### localPort

    protected  localPort





* Visibility: **protected**


### nsRandom

    protected  nsRandom = false





* Visibility: **protected**


### searchList

    protected  searchList = []





* Visibility: **protected**


### timeout

    protected  timeout = 5





* Visibility: **protected**


### transportManager

    protected  transportManager





* Visibility: **protected**


### useResolvOptions

    protected  useResolvOptions = false





* Visibility: **protected**


### useTCP

    protected  useTCP = false





* Visibility: **protected**


### nameServers

    private  nameServers = []





* Visibility: **private**


Methods
-------


### __construct

    mixed JDWX\DNSQuery\BaseQuery::__construct(array|string|null i_nameServers, ?string i_resolvConf)

Constructor - base constructor for the Notifier, Resolver and Updater



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_nameServers **array|string|null**
* i_resolvConf **?string**



### add

    void JDWX\DNSQuery\Updater::add(\JDWX\DNSQuery\RR\RR i_rr)

2.5.1 - Add To An RR set

RRs are added to the Update Section whose NAME, TYPE, TTL, RDLENGTH
and RDATA are those being added, and CLASS is the same as the zone
class.  Any duplicate RRs will be silently ignored by the primary
master.

* Visibility: **public**


#### Arguments
* i_rr **[JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)** - the RR object to be added to the zone



### checkExists

    void JDWX\DNSQuery\Updater::checkExists(string i_name, string i_type)

2.4.1 - RR set Exists (Value Independent)

At least one RR with a specified NAME and TYPE (in the zone and class
specified in the Zone Section) must exist.

For this prerequisite, a requestor adds to the section a single RR
whose NAME and TYPE are equal to that of the zone RR set whose
existence is required.  rdLength is zero and RDATA is therefore
empty.  CLASS must be specified as ANY to differentiate this
condition from that of an actual RR whose rdLength is naturally zero
(0) (e.g., NULL).  TTL is specified as zero (0).

* Visibility: **public**


#### Arguments
* i_name **string** - the RR name for the prerequisite
* i_type **string** - the RR type for the prerequisite



### checkNameInUse

    void JDWX\DNSQuery\Updater::checkNameInUse(string i_name)

2.4.4 - Name Is In Use

Name is in use.  At least one RR with a specified NAME (in the zone
and class specified by the Zone Section) must exist.  Note that this
prerequisite is NOT satisfied by empty non-terminals.

For this prerequisite, a requestor adds to the section a single RR
whose NAME is equal to that of the name whose ownership of an RR is
required.  RDLENGTH is zero and RDATA is therefore empty.  CLASS must
be specified as ANY to differentiate this condition from that of an
actual RR whose RDLENGTH is naturally zero (0) (e.g., NULL).  TYPE
must be specified as ANY to differentiate this case from that of an
RR set existence test.  TTL is specified as zero (0).

* Visibility: **public**


#### Arguments
* i_name **string** - the RR name for the prerequisite



### checkNameNotInUse

    void JDWX\DNSQuery\Updater::checkNameNotInUse(string i_name)

2.4.5 - Name Is Not In Use

Name is not in use.  No RR of any type is owned by a specified NAME.
Note that this prerequisite IS satisfied by empty non-terminals.

For this prerequisite, a requestor adds to the section a single RR
whose NAME is equal to that of the name whose non-ownership of any RRs
is required.  RDLENGTH is zero and RDATA is therefore empty.  CLASS
must be specified as NONE.  TYPE must be specified as ANY.  TTL must
be specified as zero (0).

* Visibility: **public**


#### Arguments
* i_name **string** - the RR name for the prerequisite



### checkNotExists

    void JDWX\DNSQuery\Updater::checkNotExists(string name, string type)

2.4.3 - RR set Does Not Exist

No RRs with a specified NAME and TYPE (in the zone and class denoted
by the Zone Section) can exist.

For this prerequisite, a requestor adds to the section a single RR
whose NAME and TYPE are equal to that of the RR set whose nonexistence
is required.  The RDLENGTH of this record is zero (0), and RDATA
field is therefore empty.  CLASS must be specified as NONE in order
to distinguish this condition from a valid RR whose RDLENGTH is
naturally zero (0) (for example, the NULL RR).  TTL must be specified
as zero (0).

* Visibility: **public**


#### Arguments
* name **string** - the RR name for the prerequisite
* type **string** - the RR type for the prerequisite



### checkValueExists

    bool JDWX\DNSQuery\Updater::checkValueExists(\JDWX\DNSQuery\RR\RR rr)

2.4.2 - RR set Exists (Value Dependent)

A set of RRs with a specified NAME and TYPE exists and has the same
members with the same rData values as the RR set specified here in this
section.  While RR set ordering is undefined and therefore not
significant to this comparison, the sets be identical in their
extent.

For this prerequisite, a requestor adds to the section an entire
RR set whose preexistence is required.  NAME and TYPE are that of the
RR set being denoted.  CLASS is that of the zone.  TTL must be
specified as zero (0) and is ignored when comparing RR sets for
identity.

* Visibility: **public**


#### Arguments
* rr **[JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)** - the RR object to be used as a prerequisite



### delete

    bool JDWX\DNSQuery\Updater::delete(\JDWX\DNSQuery\RR\RR rr)

2.5.4 - Delete An RR From An RR set

RRs to be deleted are added to the Update Section.  The NAME, TYPE,
rdLength and RDATA must match the RR being deleted.  TTL must be
specified as zero (0) and will otherwise be ignored by the primary
master.  CLASS must be specified as NONE to distinguish this from an
RR addition.  If no such RRs exist, then this Update RR will be
silently ignored by the primary master.

* Visibility: **public**


#### Arguments
* rr **[JDWX\DNSQuery\RR\RR](JDWX-DNSQuery-RR-RR)** - the RR object to be deleted from the zone



### deleteAll

    void JDWX\DNSQuery\Updater::deleteAll(string i_name)

2.5.3 - Delete All RR sets From A Name

One RR is added to the Update Section whose NAME is that of the name
to be cleansed of RR sets.  TYPE must be specified as ANY.  TTL must
be specified as zero (0) and is otherwise not used by the primary
master.  CLASS must be specified as ANY.  RDLENGTH must be zero (0)
and RDATA must therefore be empty.  If no such RR sets exist, then
this Update RR will be silently ignored by the primary master.

* Visibility: **public**


#### Arguments
* i_name **string** - the RR name to be removed from the zone



### deleteAny

    void JDWX\DNSQuery\Updater::deleteAny(string i_name, string i_type)

2.5.2 - Delete An RR set

One RR is added to the Update Section whose NAME and TYPE are those
of the RR set to be deleted.  TTL must be specified as zero (0) and is
otherwise not used by the primary master.  CLASS must be specified as
ANY.  RDLENGTH must be zero (0) and RDATA must therefore be empty.
If no such RR set exists, then this Update RR will be silently ignored
by the primary master

* Visibility: **public**


#### Arguments
* i_name **string** - the RR name to be removed from the zone
* i_type **string** - the RR type to be removed from the zone



### packet

    \JDWX\DNSQuery\Packet\RequestPacket JDWX\DNSQuery\Updater::packet()

Return the current internal packet object.



* Visibility: **public**




### update

    bool JDWX\DNSQuery\Updater::update(?\JDWX\DNSQuery\Packet\ResponsePacket o_response)

executes the update request with the object information



* Visibility: **public**


#### Arguments
* o_response **?\JDWX\DNSQuery\Packet\ResponsePacket** - ref to the response object or null to ignore response



### _checkName

    void JDWX\DNSQuery\Updater::_checkName(string i_name)

checks that the given name matches the name for the zone we're updating



* Visibility: **private**


#### Arguments
* i_name **string** - The name to be checked.



### expandIPv6

    string JDWX\DNSQuery\BaseQuery::expandIPv6(string i_address)

formats the given IPv6 address as a fully expanded IPv6 address



* Visibility: **public**
* This method is **static**.
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_address **string** - the IPv6 address to expand



### expandUint32

    string JDWX\DNSQuery\BaseQuery::expandUint32(int i_int)

PHP doesn't support unsigned integers, but many of the RRs return
unsigned values (like SOA), so there is the possibility that the
value will overrun on 32bit systems, and you'll end up with a
negative value.

64bit systems are not affected, as their PHP_INT_MAX value should
be 64bit (ie 9223372036854775807)

This function returns a negative integer value, as a string, with
the correct unsigned value.

* Visibility: **public**
* This method is **static**.
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_int **int** - the unsigned integer value to check



### isIPv4

    bool JDWX\DNSQuery\BaseQuery::isIPv4(string i_address)

returns true/false if the given address is a valid IPv4 address



* Visibility: **public**
* This method is **static**.
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_address **string** - the IPv4 address to check



### isIPv6

    bool JDWX\DNSQuery\BaseQuery::isIPv6(string i_address)

returns true/false if the given address is a valid IPv6 address



* Visibility: **public**
* This method is **static**.
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_address **string** - the IPv6 address to check



### closeSockets

    void JDWX\DNSQuery\BaseQuery::closeSockets()

give users access to close all open sockets on the resolver object; resetting each
array, calls the destructor on the Socket object, which calls the close()
method on each object.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)




### getNameServers

    string[] JDWX\DNSQuery\BaseQuery::getNameServers()

Gets the currently-configured name servers or loads them from the default resolv.conf
if none are specified.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)




### setDNSPort

    static JDWX\DNSQuery\BaseQuery::setDNSPort(int i_dnsPort)

Set the DNS server port to use.  (Default is 53 for both TCP and UDP DNS.)



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_dnsPort **int**



### setDNSSEC

    static JDWX\DNSQuery\BaseQuery::setDNSSEC(bool i_dnssec)

Request DNSSEC values, by setting the DO flag to 1; this actually makes
the resolver add an OPT RR to the additional section, and sets the DO flag
in this RR to 1



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_dnssec **bool** - Whether to use DNSSEC.



### setDNSSECADFlag

    static JDWX\DNSQuery\BaseQuery::setDNSSECADFlag(bool i_dnssecADFlag)

set the DNSSEC AD (Authentic Data) bit on/off; the AD bit on the request
side was previously undefined, and resolvers we instructed to always clear
the AD bit when sending a request.

RFC6840 section 5.7 defines setting the AD bit in the query as a signal to
the server that it wants the value of the AD bit, without needed to request
all the DNSSEC data via the DO bit.

* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_dnssecADFlag **bool**



### setDNSSECCDFlag

    static JDWX\DNSQuery\BaseQuery::setDNSSECCDFlag(bool i_dnssecCDFlag)

set the DNSSEC CD (Checking Disabled) bit on/off; turning this off means
that the DNS resolver will perform its own signature validation so the DNS
servers simply pass through all the details.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_dnssecCDFlag **bool**



### setDNSSECPayloadSize

    static JDWX\DNSQuery\BaseQuery::setDNSSECPayloadSize(int i_dnssecPayloadSize)

the EDNS(0) UDP payload size to use when making DNSSEC requests
see RFC 4035 section 4.1 - EDNS Support.

there are some different ideas on the suggested size to support; but it seems to
be "at least" 1220 bytes, but SHOULD support 4000 bytes.  If this is not
set, the default is 4000 bytes.

* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_dnssecPayloadSize **int** - Payload size in bytes.



### setLocalAddress

    static JDWX\DNSQuery\BaseQuery::setLocalAddress(string i_localHost)

Set the local IP address to use.  (Default is empty, which means to use the
default local IP address.)



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_localHost **string**



### setLocalPort

    static JDWX\DNSQuery\BaseQuery::setLocalPort(int i_localPort)

Set the local port to use.  (Default is 0, which means to use a
local port selected by the OS.)



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_localPort **int** - Local port value to use



### setNameServer

    mixed JDWX\DNSQuery\BaseQuery::setNameServer(string i_nameServer)

Shortcut to set a single name server.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_nameServer **string** - IPv4 or IPv6 address of the desired name server



### setNameServers

    mixed JDWX\DNSQuery\BaseQuery::setNameServers(string[] i_nameServers)

Sets the name servers to be used, specified as IPv4 or IPv6 addresses.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_nameServers **string[]** - a list of IPv4 or IPv6 addresses



### setRandomizeNameServers

    static JDWX\DNSQuery\BaseQuery::setRandomizeNameServers(bool i_randomize)

Set whether to randomize the name server list.  (Default is false.)



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_randomize **bool** - True to randomize the name server list, false to not randomize



### setTimeout

    static JDWX\DNSQuery\BaseQuery::setTimeout(int i_timeout)

Set the timeout value to use for socket connections.  (Default is 5 seconds.)



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_timeout **int** - Timeout value in seconds.



### setUseResolvOptions

    static JDWX\DNSQuery\BaseQuery::setUseResolvOptions(bool i_useResolvOptions)

Set whether to use options found in resolv.conf if one is parsed.

Note that this will not affect the use of the resolv.conf file if it is loaded from the
constructor.  So if you want this option, set it and then manually call useResolvConf().

* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_useResolvOptions **bool** - Whether to use options found in resolv.conf



### setUseTCP

    static JDWX\DNSQuery\BaseQuery::setUseTCP(bool i_useTCP)

Default to using TCP for requests.  (TCP will always be used for large
requests or AXFR requests.)



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_useTCP **bool** - Whether to use TCP for requests by default.



### signSIG0

    void JDWX\DNSQuery\BaseQuery::signSIG0(\JDWX\DNSQuery\RR\SIG|string i_filename)

Add a SIG RR object for authentication.



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_filename **[JDWX\DNSQuery\RR\SIG](JDWX-DNSQuery-RR-SIG)|string** - a signature or the name of a file to load the signature from.



### signTSIG

    void JDWX\DNSQuery\BaseQuery::signTSIG(\JDWX\DNSQuery\RR\TSIG|string i_keyName, string i_signature, string i_algorithm)

Add a TSIG RR object for authentication



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_keyName **[JDWX\DNSQuery\RR\TSIG](JDWX-DNSQuery-RR-TSIG)|string** - Key name to use for the TSIG RR
* i_signature **string** - Key to sign the request.
* i_algorithm **string** - Algorithm to use



### useResolvConf

    static JDWX\DNSQuery\BaseQuery::useResolvConf(?string i_resolvConf)

sets the name servers to be used, specified as IPv4 or IPv6 addresses



* Visibility: **public**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_resolvConf **?string** - Filename to parse in the resolv.conf format or null to use the default resolv.conf file



### sendPacket

    \JDWX\DNSQuery\Packet\ResponsePacket JDWX\DNSQuery\BaseQuery::sendPacket(\JDWX\DNSQuery\Packet\RequestPacket i_request, bool i_useTCP)

Sends a RequestPacket



* Visibility: **protected**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_request **[JDWX\DNSQuery\Packet\RequestPacket](JDWX-DNSQuery-Packet-RequestPacket)** - Packet object to send
* i_useTCP **bool** - True to skip straight to TCP, false to try UDP first.



### parseOptions

    void JDWX\DNSQuery\BaseQuery::parseOptions(string i_options)

parses the options line from a resolv.conf file; we don't support all the options
yet, and using them is optional.



* Visibility: **private**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_options **string** - The &quot;options&quot; string from the resolv.conf file.



### sendTCPRequest

    \JDWX\DNSQuery\Packet\ResponsePacket JDWX\DNSQuery\BaseQuery::sendTCPRequest(string i_ns, string i_data, bool i_axfr)

sends a DNS request using TCP



* Visibility: **private**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_ns **string** - Name server to use for the request
* i_data **string** - Raw DNS packet data
* i_axfr **bool** - Whether this is a zone transfer request



### sendUDPRequest

    \JDWX\DNSQuery\Packet\ResponsePacket JDWX\DNSQuery\BaseQuery::sendUDPRequest(string i_ns, string i_data)

sends a DNS request using UDP



* Visibility: **private**
* This method is defined by [JDWX\DNSQuery\BaseQuery](JDWX-DNSQuery-BaseQuery)


#### Arguments
* i_ns **string** - the name server to use for the request
* i_data **string** - the raw DNS packet data


