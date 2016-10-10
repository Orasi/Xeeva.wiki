# Description
Selenium by default sees everything on a webpage as an generic webelement . No textboxes/editboxes, webtables, or radio buttons. For people just coming into Selenium, some methods aren’t always valid for specific webelement types or it is difficult to interact with other types such as Webtable or RadioGroups. The interfaces were created to make this easier. Anytime you interact with one of these interface elements, it is logged automatically and reported, where that would be a separate step for the user.

An important thing to note, is that all interfaces will inherit (or share) from [Element](https://github.com/Orasi/Selenium-Java-Core/wiki/Element.java). All methods that exist in Element, will exist in Button, Listbox, Checkbox, etc. This not only allows easy expansion and portability among interfaces, but also give interfaces unique methods that are only relevant to itself. Where a Checkbox has check(), uncheck(), and toggle(), it has no relevance to other interface types. You are not going to use a getCellData() from Webtable on a Textbox. Defining methods such as this makes it easier for the user to know when and how to use methods. Currently, some interfaces have very little unique methods and only exist for easy identification of what it is.

There are methods that are inherited from Element, but are overridden in the interface method. Such methods are clicks. A click in a Button interface does the same click in a Link interface. The only difference is when the interaction gets logs, the interface type that did the click gets logged for easier readability. The Button log will read, "Clicked Button..." and the Link reads "Clicked Link... ".

# Usability

```java
@FindBy(id= "RememberPasswordCheckbox")
private Checkbox chkRememberPassword;

public void login(String username, String password){
 //Init the driver
 DesiredCapabilities caps = new DesiredCapabilities.firefox();
 OrasiDriver driver = new OrasiDriver(caps);
 driver.get("http://localhost:8080");
	
 //Find and interact using four methods

 //Method 1 - Create Interface object for the element, and interact with the object (Not using PageFactory @FindBy).
 Textbox txtUsername = driver.findTextbox(By.id("username"));
 txtUsername.set(username);	

 //Method 2 - Creating a By locator, then searching for and interacting with element
 By passwordLocator = By.name("employee[password]");
 driver.findTextbox(passwordLocator)).set(password);

 //Method 3 - PageFactory method, using @FindBy outside of the method (See at top of this code)
 chkRememberPassword.uncheck();

 //Method 4 - Using standard Selenium format
 driver.findButton(By.className("btn")).click();
	
driver.quit();
}
```

While method 1, 2 and 3 seem bulkier since they are two or three lines, but they have place and a simple role when used. There will be locator values that are extremely long, mainly when dealing with XPaths. This can look messy. Using the first three methods allows you to place the locating pieces at a different area in your code, and keep it away from the main area of your code. This can result in cleaner and easier to read code. Below I will go into detail on when it is best to use these methods, and when not too. 

* **Method 1**
 
 While this method makes the core code look very tidy, it should only be used rarely. If you try to store the element too early before it is ready to be interacted with or on the webpage, this may slow your script run down as the script will wait the for element to appear, if the element appears. The best case to use this is when you need you to interact with the same object constantly over a period of time, such a WebTable. In the above example, since the Textbox has already be located due to the findTextbox(), Selenium will not need to send a query command to the server to search for the element. It will constantly use the results of the find command over and over. If you are validating the contents of the Webtable, then this saves processing time as you are only having the driver send one command instead of two.

* **Method 2**

 This method, along with method 3, are the recommended methods. You can create the By locator anywhere in you code, and use it when needed. In the example, the By locator was created next to its interaction, but it could of been created at the top of the file where the @FindBy exists.

* **Method 3**

 Using the PageFactory @FindBy, you are combining method 1 and 2. The result of the examples @FindBy is called a proxy stored as a Checkbox. This means, the driver find command runs behind the scenes, but is not started until the chkRememberPassword is interacted with. This makes the core code look very clean as we only have to call _chkRememberPassword.uncheck()_. What makes this different from method 1 is the fact you are dealing with proxy and do not have to worry about when the find command is called in your code. 

 Choosing between method 2 and 3 is up to what the coder feels is cleaner, sacrifice lines to make code look clean, or use the fewest lines possible while still achieving easy readability.

* **Method 4**

 This is the standard method of using Selenium. The only time this will not make much of a difference is when you Web Application Under Test uses clear, concise naming conventions and you do not have to use many xpaths. In addition, it is still valid to store the locator string as a field and use it in the find command.

```java
//Assume top of class file or in a property file
String locatorForButton = "//*[@id='accordion']/div/div[6]/div[1]/a[2]";

//Further in class file
driver.findButton(By.xpath(locatorForButton)).click();