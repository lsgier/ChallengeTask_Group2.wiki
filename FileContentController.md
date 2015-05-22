The goal is to give a short overview of the FileContentController, whose task is to split up the files into blocks/chunks and fetch them again.

- public int writeFile(File file, ByteBuffer buffer, long bufSize, long writeOffset) throws BusyException {...}

- public byte[] readFile(File file, long size, long offset) throws CRCException {...}
