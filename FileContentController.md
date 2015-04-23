The goal is to give a short overview of the FileContentController, whose task is to split up the files into blocks/chunks and fetch them again.

- public File createFile(String fileName, byte[] content) {}

If a file needs to be created and put into the DHT, this is the method to invoke.
Parameters are the filename and a byte array. The byte array datatype might change, depending on TomP2P put/get functionality.

- public byte[] getFileContent(File file) {}

It is supposed that the file object is already returned in another controller and that this class just gathers all the information. That's why the only argument is of type File.

- public void putIntoDHT(Number160 ID, File file) {}

Simple key/value injection into DHT for object of type File.

- public void putIntoDHT(Number160 ID, Block block) {}

Simple key/value injection into DHT for object of type Block.

- public Block getBlockDHT(Number160 ID) {}

Retrieving a Block object via typical get(ID) TomP2P call

_____________________________________________________________________

