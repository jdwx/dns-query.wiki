JDWX\DNSQuery\Exception
===============

Exception type used by DNSQuery




* Class name: Exception
* Namespace: \JDWX\DNSQuery
* Parent class: Exception





Properties
----------


### request

    private mixed request





* Visibility: **private**


### response

    private mixed response





* Visibility: **private**


Methods
-------


### __construct

    mixed JDWX\DNSQuery\Exception::__construct(string i_message, int i_code, ?\JDWX\DNSQuery\Exception i_previous, ?\JDWX\DNSQuery\Packet\RequestPacket i_request, ?\JDWX\DNSQuery\Packet\ResponsePacket i_response)

Constructor - overload the constructor so we can pass in the request
              and response object (when it's available)



* Visibility: **public**


#### Arguments
* i_message **string** - the exception message
* i_code **int** - the exception code
* i_previous **?\JDWX\DNSQuery\Exception** - the previous Exception object, if one exists
* i_request **?\JDWX\DNSQuery\Packet\RequestPacket** - the RequestPacket object for this request, if available
* i_response **?\JDWX\DNSQuery\Packet\ResponsePacket** - the ResponsePacket object for this request, if available



### getRequest

    ?\JDWX\DNSQuery\Packet\RequestPacket JDWX\DNSQuery\Exception::getRequest()

returns the RequestPacket object (if available)



* Visibility: **public**




### getResponse

    ?\JDWX\DNSQuery\Packet\ResponsePacket JDWX\DNSQuery\Exception::getResponse()

returns the ResponsePacket object (if available)



* Visibility: **public**



