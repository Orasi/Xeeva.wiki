#Description
This class hooks into the [ExcelDocumentReader](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/ExcelDocumentReader.java) to retrieve data from an excel file as an Object[][] for TestNG. Here is the [Wiki link](https://github.com/Orasi/Selenium-Java-Core/wiki/ExcelDocumentReader.java) for ExcelDocumentReader. 

#Required JARs
* [jxl](http://mvnrepository.com/artifact/net.sourceforge.jexcelapi/jxl)
* [poi-ooxml](http://mvnrepository.com/artifact/org.apache.poi/poi-ooxml)

#What is a TestNG DataProvider
The TestNG expects an Object[][] to be returned. The data in this field will be used in the test. If multiple rows exist in the field, then the test will repeat for each row returned. 

#Using the Excel Data Provider with TestNG
##Retrieving all data
```java
@DataProvider(name = "dataProviderName")
public Object[][] scenarios() {
	return new ExcelDataProvider("pathToFile", "sheetName").getTestData();
}
```
 * **pathToFile** refers to either the absolute filepath on the system, or its referenced path in the project. When keeping the xlsx in the project, then the starting path is "src/test/resources/remaining/path.xlsx". It is recommend to keep the folder path in an Enum or Constant field for easier maintenence. 
 * **sheetName** is required to specify which sheet is to be read from

All data in the sheet will be read and dynamically build the Object dual array. Number of columns or rows does not matter as each test case can be different. An important thing to remember is the order of the columns need to match the order of the parameter fields in your test case. There is no getting around this with the Excel Provider.

##Retrieving one row of data
```java
@DataProvider(name = "dataProviderName")
public Object[][] scenarios() {
	return new ExcelDataProvider("pathToFile", "sheetName", intRow).getTestData();
}
```
 * **pathToFile** refers to either the absolute filepath on the system, or its referenced path in the project. When keeping the xlsx in the project, then the starting path is "src/test/resources/remaining/path.xlsx". It is recommend to keep the folder path in an Enum or Constant field for easier maintenence. 
 * **sheetName** is required to specify which sheet is to be read from
 * **intRow** will only run the desired row. If 2 is entered, then the second row of data (skipping row one that expects column headers) will be read and stored in the Object dual array.

The same action is done as the prior statement, but the Object dual array will only contain one row. This is preferred for debugging failing data sets.