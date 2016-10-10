#Description
[Base64Coder](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/Base64Coder.java) is a class that has three roles. Encode text, decode text, and provide a runtime method to encode text on the fly for the user. Please keep this in mind, this is **encoding** text and not **encrypting**. The main purpose is to hide text data as unreadable strings instead of plain text. If your project requires encryption, you will have to create or import an encryption tool into your project. At a future date, we may add an encryption class.

##Encoding text
The primary function to use is used for encoding is [encodeString(String)](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/Base64Coder.java#L78). This function accepts a string and will output an encoded string. There are additional methods that can be used that range from encoding a multi-line string and encoding different byte offset and processes.
 * String encodeString(String s)
  * **This is the main method to use**
  * Encodes a string into Base64 format. No blanks or line breaks are inserted.
  * @param s A String to be encoded.

 * char[] encode(byte[] in)
  * Encodes a byte array into Base64 format. No blanks or line breaks are inserted in the output. 
  * @param in An array containing the data bytes to be encoded.

 * char[] encode(byte[] in, int iLen)
  * Encodes a byte array into Base64 format. No blanks or line breaks are inserted in the output.
  * @param in An array containing the data bytes to be encoded.
  * @param iLen Number of bytes to process in param <code>in</code>.

 * char[] encode(byte[] in, int iOff, int iLen)
  * Encodes a byte array into Base64 format. No blanks or line breaks are inserted in the output.
  * @param in An array containing the data bytes to be encoded.
  * @param iOff Offset of the first byte in param <code>in</code> to be processed.
  * @param iLen Number of bytes to process in param <code>in</code>, starting at param <code>iOff</code>.

 * String encodeLines(byte[] in)
  * Encodes a byte array into Base 64 format and breaks the output into lines of 76 characters. This method is compatible with <code>sun.misc.BASE64Encoder.encodeBuffer(byte[])</code>.
   
 * String encodeLines(byte[] in, int iOff, int iLen, int lineLen, String lineSeparator)
  * Encodes a byte array into Base 64 format and breaks the output into  lines.
  * @param in An array containing the data bytes to be encoded.
  * @param iOff Offset of the first byte in param <code>in</code> to be processed.
  * @param iLen Number of bytes to be processed in param <code>in</code>, starting at param <code>iOff</code>.
  * @param lineLen Line length for the output data. Should be a multiple of 4.
  * @param lineSeparator The line separator to be used to separate the output lines.
    
##Quickly Encoding Text
There is a built in ["main" method](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/Base64Coder.java#L36-L39) that will encode text for you. Find the following line, update the *"stringToEncode"* with the text to encode.
```java
byte[] toEncode = "stringToEncode".getBytes(); 
```
In your project, run from this class, and the encoded text will be printed out to the console.
*Console output*

![](https://github.com/Orasi/Selenium-Java-Core/blob/gh-pages/images/wiki/utils/base64Coder/encodingQuickly.PNG)
    
From the screenshot, the encoded string for "stringstoEncode" is "c3RyaW5nVG9FbmNvZGU="

##Decoding text
Like the encoding, there is a main decode method, [decodeString(String)](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/Base64Coder.java#L193). This method expects an encoded string to be passed in, and will return that string as decoded text. Also like encoding, there are additional ways to decode.

* String decodeString(String s)
  * **This is the main method to use**
  * Decodes a string from Base64 format. No blanks or line breaks are allowed within the Base64 encoded input data.
  * @param s A Base64 String to be decoded.
 
* byte[] decodeLines(String s)
 * Decodes a byte array from Base64 format and ignores line separators, tabs and blanks. CR, LF, Tab and Space characters are ignored in the input data. This method is compatible with <code>sun.misc.BASE64Decoder.decodeBuffer(String)</code>.
 
* byte[] decode(String s)
 * Decodes a byte array from Base64 format. No blanks or line breaks are allowed within the Base64 encoded input data.
 * @param s A Base64 String to be decoded.

* byte[] decode(char[] in)
 * Decodes a byte array from Base64 format. No blanks or line breaks are allowed within the Base64 encoded input data.
 * @param in A character array containing the Base64 encoded data.

* byte[] decode(char[] in, int iOff, int iLen)
 * Decodes a byte array from Base64 format. No blanks or line breaks are allowed within the Base64 encoded input data.
 * @param in A character array containing the Base64 encoded data.
 * @param iOff Offset of the first character in param <code>in</code> to be processed.
 * @param iLen Number of characters to process in param <code>in</code>, starting at param <code>iOff</code>.

##Decoding encoded text in your scripts
A common standard that is seen is that passwords and other sensitive data is not allowed to be stored in plain text. Using the [Quickly Encoding Text Example](https://github.com/Orasi/Selenium-Java-Core/wiki/Base64Coder.java#quickly-encoding-text), let's use store the encoded text as a Constant string like it is a password so it is not plain text.
```java
String encodedPassword = "c3RyaW5nVG9FbmNvZGU=";
```

When we want to decode that text for use, we call the decodeString method to decode the encoded password, so your methods may use them without ever having to store the plain text version of the password.
```java
String encodedPassword = "c3RyaW5nVG9FbmNvZGU=";
String decodedPassword = Base64Coder.decodeString(encodedPassword)
```

Additionally, there are other methods in the core that make use of decoding the encoded text. If you are using the [Textbox Interfaces](https://github.com/Orasi/Selenium-Java-Core/wiki/TextboxImpl.java), it has a built-in method that will take your encoded string, and set it to a text box after decoding it. Below are two examples.

 * Assumes driver is an instance of [OrasiDriver](https://github.com/Orasi/Selenium-Java-Core/wiki/OrasiDriver.java)
```
String encodedPassword = "c3RyaW5nVG9FbmNvZGU=";

//Assuming driver is an instance of OrasiDriver
driver.findTextbox(By.id("textbox-id")).setSecure(encodedPassword);
```
 * Using PageFactory interfaces
```java
@FindBy(id = "textbox-id")
private Textbox txtMyTextbox;

String encodedPassword = "c3RyaW5nVG9FbmNvZGU=";

txtMyTextbox.setSecure(encodedPassword);
```