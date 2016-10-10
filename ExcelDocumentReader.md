#Description
This class reads Excel files and returns all data found in a String[][]. 

#Required JARs
* [jxl](http://mvnrepository.com/artifact/net.sourceforge.jexcelapi/jxl)
* [poi-ooxml](http://mvnrepository.com/artifact/org.apache.poi/poi-ooxml)

#Using ExcelDocumentReader
Currently there are two constructors and four public methods. This class is up for review to be refactored and cleaned up. It will most likely move to a default constructor and pass the filepath, sheetname and row to read as parameters for a single method rather than having four methods. The remaining methods and constructor would be marked as @Deprecated

Constructors
* ExcelDocumentReader()
* ExcelDocumentReader(String filepath)

Currently, if you pass in the filepath during instantiation, then you are not required to pass it in using a method. This logic is up for review.

Methods
 * readData(String sheetName) - Simplest form. Returns all data
 * readData(String sheetName, int rowToRead) - Returns only the row defined in rowToRead
 * readData(String filepath, String sheetName) - Overrides constructor filepath if it was defined. Returns all data
 * readData(String filepath, String sheetName, int rowToRead) - Main method. Will be pushed for to be used as default.