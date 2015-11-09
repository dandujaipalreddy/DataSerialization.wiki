Welcome to the DataSerialization wiki!

# Serialization
-->**Serialization is the process of converting an object into a stream of bytes in order to store the object or transmit it to memory, a database, or a file. Its main purpose is to save the state of an object in order to be able to recreate it when needed. The reverse process is called deserialization**.

-->_The process of translating a data structure and its object state into a format that can be stored in a memory buffer, file or transported on a network.End goal being that it can be reconstructed in another computer environment_

#Why We Need to Serialize the Data?
* Persist Objects [Store and later Retrieve them] 
* A method of transferring data through the wires
* Perform Remote Procedural Calls 
* Create Distributed Objects [CORBA,Java RMI,ICE]

## For some of the above features to be useful,architecture independence must be maintained. 

For example, for  maximal use of distribution, a computer running on a different hardware architecture should be able to reliably  reconstruct a serialized data stream, regardless of endianness. This means that the simpler and faster procedure  of directly copying the memory layout of the data structure cannot work reliably for all architectures. Serializing the data structure in an architecture independent format means preventing the problems of byte ordering, memory layout, or simply different ways of representing data structures in different programming languages.

# SO Our Goal now is to find out
## platform and language neutral way of serializing structured data for use in communication protocols, data storage etc.

# The following are some of the solutions 
1. XML
2.JSON
3.Protocol Buffers
4.Apache Thrift
5.Apache Avro
