The goal is to give a short overview of the FileContentController, whose task is to split up the files into blocks/chunks and fetch them again.
The two methods are writeFile(...) and readFile(...), which write data to blocks and read data from blocks, respectively.

- **public int writeFile(File file, ByteBuffer buffer, long bufSize, long writeOffset) throws BusyException {...}**

We split our files into blocks of constant size (constant can be accessed through __challengetask.group02.Constants__



- public byte[] readFile(File file, long size, long offset) throws CRCException {...}
