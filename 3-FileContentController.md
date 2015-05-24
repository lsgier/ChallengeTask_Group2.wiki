The goal is to give a short overview of the _FileContentController_ class, whose task is to split up the files into blocks/chunks and fetch them again.
The two methods are _writeFile(...)_ and _readFile(...)_, which write data to blocks and read data from blocks, respectively.

**public int writeFile(File file, ByteBuffer buffer, long bufSize, long writeOffset) throws BusyException {...}**

We split our files into blocks of constant size (constant can be accessed through _challengetask.group02.Constants_)
The arguments are the file, which the data has to be written into, the buffer constaining the data, the size that has to be written and the offset indicating where to start writing.
The main loop of the method creates new blocks of constant size, assigns the blocks to the file and pushes the blocks into the DHT.
At the end the file itself is pushed into the DHT.
Everything regarding DHT functionality is handled via the DHTPutGetHelper layer.

**public byte[] readFile(File file, long bufSize, long writeOffset) throws CRCException {...}**

The buffer is omitted since we only have to read, all other arguments are consistent with the _writeFile(...)_ arguments. The main loop checks which blocks belong to the file (identified by a _Number160_ ID). Each block tries to be received from the DHT, the checksum is calculated and checked accordingly and then the file is written to the output byte array.

Ways of parallelizing the block fetching failed because of how FUSE reads blocks: It does so by issuing many _read(...)_ requests, which are executed sequentially. These requests are usually of small size, which makes parallelising it nonsensical.