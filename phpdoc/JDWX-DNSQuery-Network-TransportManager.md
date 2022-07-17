JDWX\DNSQuery\Network\TransportManager
===============

Class TransportManager

Tracks a set of network transports used for DNS queries to allow them
to be reused.

Calling TransportManager::acquire() will return a suitable instance for the
specified type.  One will be returned from the internal pool if available.
If not, a new transport will be created.

When finished, pass that transport back to the manager via
TransportManager::release().  This will return it to the internal pool for
reuse.  In the event of a problem or network issue, explicitly unset the
transport or just allow it to fall out of scope.


* Class name: TransportManager
* Namespace: \JDWX\DNSQuery\Network
* This class implements: Countable




Properties
----------


### localAddress

    protected  localAddress





* Visibility: **protected**


### localPort

    protected  localPort





* Visibility: **protected**


### timeout

    protected  timeout





* Visibility: **protected**


### transports

    protected  transports = []





* Visibility: **protected**


Methods
-------


### __construct

    mixed JDWX\DNSQuery\Network\TransportManager::__construct(null|string i_localAddress, null|int i_localPort, int i_timeout)

Construct a new transport manager with specified local settings.

The parameters set here are those that need to be consistent for all members
of the pool in order for using the pool to make sense.

* Visibility: **public**


#### Arguments
* i_localAddress **null|string** - The local address to bind to or null for default.
* i_localPort **null|int** - The local port to bind to or null for default.
* i_timeout **int** - The timeout for transports under management.



### flush

    void JDWX\DNSQuery\Network\TransportManager::flush()

Close all sockets in the pool.



* Visibility: **public**




### hashTransport

    string JDWX\DNSQuery\Network\TransportManager::hashTransport(\JDWX\DNSQuery\Network\ITransport i_transport)

Hash the specified transport for storing it in the pool.



* Visibility: **private**
* This method is **static**.


#### Arguments
* i_transport **[JDWX\DNSQuery\Network\ITransport](JDWX-DNSQuery-Network-ITransport)** - The transport to hash.



### acquire

    mixed JDWX\DNSQuery\Network\TransportManager::acquire(int i_type, string i_nameserver, int i_port)





* Visibility: **public**


#### Arguments
* i_type **int**
* i_nameserver **string**
* i_port **int**



### count

    int JDWX\DNSQuery\Network\TransportManager::count()

Count the transports in the pool.

This is mainly used in testing.

* Visibility: **public**




### release

    void JDWX\DNSQuery\Network\TransportManager::release(\JDWX\DNSQuery\Network\ITransport i_transport)

Release the specified transport back to the pool.



* Visibility: **public**


#### Arguments
* i_transport **[JDWX\DNSQuery\Network\ITransport](JDWX-DNSQuery-Network-ITransport)** - The transport to release.


