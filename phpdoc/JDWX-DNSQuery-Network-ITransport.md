JDWX\DNSQuery\Network\ITransport
===============

Interface definition for DNS network transports.




* Interface name: ITransport
* Namespace: \JDWX\DNSQuery\Network
* This is an **interface**






Methods
-------


### getNameServer

    mixed JDWX\DNSQuery\Network\ITransport::getNameServer()

Get the IPv4 or IPv6 address of the name server associated with this transport.



* Visibility: **public**




### getPort

    mixed JDWX\DNSQuery\Network\ITransport::getPort()

Get the (name server's) port number associated with this transport.



* Visibility: **public**




### getType

    int JDWX\DNSQuery\Network\ITransport::getType()

Get the type of the transport.



* Visibility: **public**




### sendRequest

    mixed JDWX\DNSQuery\Network\ITransport::sendRequest(\JDWX\DNSQuery\Packet\RequestPacket i_request)

Send a request over this transport.



* Visibility: **public**


#### Arguments
* i_request **[JDWX\DNSQuery\Packet\RequestPacket](JDWX-DNSQuery-Packet-RequestPacket)**



### receiveResponse

    \JDWX\DNSQuery\Packet\ResponsePacket JDWX\DNSQuery\Network\ITransport::receiveResponse()

Read a response from this transport.



* Visibility: **public**



