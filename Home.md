Welcome to the DataSerialization wiki!

# Serialization
**Serialization is the process of converting an object into a stream of bytes in order to store the object or transmit it to memory, a database, or a file. It's main purpose is to save the state of an object in order to be able to recreate it when needed. The reverse process is called deserialization**.

_The process of translating a data structure and its object state into a format that can be stored in a memory buffer, file or transported on a network.End goal being that it can be reconstructed in another computer environment_

#Why We Need to Serialize the Data?
* Persist Objects [Store and later Retrieve them] 
* A method of transferring data through the wires
* Perform Remote Procedural Calls 
* Create Distributed Objects [CORBA,Java RMI,ICE]

### For some of the above features to be useful,architecture independence must be maintained. 

> For example, for  maximal use of distribution, a computer running on a different hardware architecture should be able to reliably  reconstruct a serialized data stream, regardless of endianness. This means that the simpler and faster procedure  of directly copying the memory layout of the data structure cannot work reliably for all architectures. Serializing the data structure in an architecture independent format means preventing the problems of byte ordering, memory layout, or simply different ways of representing data structures in different programming languages.

### So Our Goal now is to find out
**_platform and language neutral way of serializing structured data for use in communication protocols, data storage etc._**

# The following are some of the solutions 
1. XML
2.JSON 
3.Protocol Buffers
4.Apache Thrift
5.Apache Avro and many more

# Google Protocol Buffers
* Protocol buffers are a language-neutral, platform-neutral extensible mechanism for serializing structured data.
* Protocol Buffers is widely used at Google for storing and interchanging all kinds of structured information. The method serves as a basis for a custom remote procedure call (RPC) system that is used for nearly all inter-machine communication at Google.
* Protocol Buffers is very similar to the Apache Thrift protocol (used by Facebook for example), except that the public Protocol Buffers implementation does not include a concrete RPC protocol stack to use for defined services.
* PB was designed to be layered over an (existing) RPC mechanism.

# Apache Thrift
* "A software framework for scalable cross-language services development".In simpler words, it allows for easy exchange of data between applications written in different languages.
* Thrift also provides us RPC framework.
* Thrift allows developers to define datatypes and service interfaces in a single language-neutral file and generate all the necessary code to build RPC clients and servers
* Unlike Protocol Buffers,Thrift makes RPC a first class citizen.Thrift compiler provides a variety of transport options (network, file, memory),and also tries to target many more languages.

# Apache Avro
* Avro was designed by Doug Cutting,the creator of Hadoop with the goal of making it more friendly to dynamic environments (Python, Ruby, Pig, Hive, etc) where code generation is often an unnecessary and an unwanted step.
* In Avro,Data is always accompanied by schema
* Support for dynamic typing-code generation is not required
* The data is not tagged resulting in small serialization size
* Avro is also an RPC framework

[More about Avro](https://blog.cloudera.com/blog/2011/05/three-reasons-why-apache-avro-data-serialization-is-a-good-choice-for-openrtb/)

# Comparisons

#References
[Which One To Use](https://www.igvita.com/2011/08/01/protocol-buffers-avro-thrift-messagepack/)
[Performance Comparison](https://code.google.com/p/thrift-protobuf-compare/wiki/Benchmarking) 
[Performance Comparison](https://github.com/eishay/jvm-serializers/wiki)