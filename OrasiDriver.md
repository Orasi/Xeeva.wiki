#Description
The [OrasiDriver](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/OrasiDriver.java) is an extension of the Selenium WebDriver. It contains all the original functionality of the original WebDriver, with enhancement and methods that hook into other areas of the core classes.

##Driver Creation
By passing in DesiredCapabilities, the OrasiDriver will load which ever driver is requested. If a URL is sent along with DesiredCapabilities, then a RemoteWebDriver is created.

###Creating a local OrasiDriver
```java
DesiredCapabilities caps = DesiredCapabilities.chrome();
caps.setCapability("platform", "Windows 8.1");
caps.setCapability("version", "46.0");

//Instantiate the driver with the DesiredCapabilities
OrasiDriver driver = new OrasiDriver(caps);
```

###Creating a Remote OrasiDriver
```java
DesiredCapabilities caps = DesiredCapabilities.chrome();
caps.setCapability("platform", "Windows 8.1");
caps.setCapability("version", "46.0");
URL url = new URL("http://<SauceUser>:<SauceAccessKey>@ondemand.saucelabs.com:80/wd/hub");

//Instantiate the driver with the DesiredCapabilities
OrasiDriver driver = new OrasiDriver(caps, url);
```

##Simpler Timeout methods
Setting timeouts isn't immediately apparent to new users to Selenium, or not familiar with Java. To access them, you must go into driver.manage().timeouts() to set the timeouts. New methods were created to bring that to the main level of the driver.

* Javascript timeouts
Sets the amount of time to wait for an asynchronous script to finish execution before throwing an error. This works only for Assync scripts (executeAsyncScript).
 * Old Method: driver.manage().timeouts().setScriptTimeout(timeout, TimeUnit.SECONDS);
 * New Method: driver.setScriptTimeout(timeout);
 * Additional Method: driver.getScriptTimeout();

* Page timeouts 
**NOTE**: Setting page timeouts is not a valid option for Safari drivers
This sets the timeout that the driver will wait for the page to load when navigating to a page, using methods such as 'driver.get()' or 'driver.navigate()'.  This should in general be a generous amount of time like 30-60 seconds or so.  
 * Old Method: driver.manage().timeouts().pageLoadTimeout(timeout, TimeUnit.SECONDS);
 * New Method: driver.setPageTimeout(timeout);
 * Additional Method: driver.getPageTimeout();

* Element timeouts
This timeout sets the amount of time that the driver will poll the DOM when looking for an element.  It is only applicable when using the methods findElement() and findElements().  If you need to change the timeout during run time, it is best practice to return the timeout to the default timeout after your code is executed.
 * Old Method: driver.manage().timeouts().implicitlyWait(timeout, TimeUnit.SECONDS);
 * New Method: driver.setElementTimeout(timeout)
 * Additional Method: driver.getElementTimeout();

Having timeout retrieval methods along with the set methods allow the user to have functionality they didn't have before. Prior, the user did not know the current timeout value of the driver. He would have to rely on setting the value back to a default time usually contained as a property. With the ability to see what the current timeout is, the user can now modify the timeout, run his code, the reset the timeout to what is was.
```java
//Resetting what the original timeout was
int currentTimeout = driver.getElementTimeout();
driver.setElementTimeout(0);

//do stuff

driver.setElementTimeout(currentTimeout);
```

##Easier access to Execute Javascript and get the Session ID
To execute Javascript in WebDriver, you must either create a Javascript Executor or cast the WebDriver as a Javascript Executor. With OrasiDriver, it is handled as a single method call, the casting occurs in the driver itself.

* Javascript
 * Old method: ((JavascriptExecutor) driver).executeScript(String script, Object... parameters);
 * New method: driver.executeJavaScript(String script, Object... parameters);

* AsyncJavascript
 * Old method: ((JavascriptExecutor) driver).executeAsyncScript(String script, Object... parameters);
 * New method: driver.executeAsyncJavaScript(String script, Object... parameters);

* Session ID
 * Old method: ((RemoteWebDriver) driver).getSessionId().toString();
 * New method: driver.getSessionId();

##Access to the Element Interfaces
Normally in Selenium, to find an element, you would use the command “driver.findElement()”. With the OrasiDriver, you can now see elements as their actual type( driver.findTextbox(), driver.findWebtable(), etc…). This allows different types of Selenium implementations (frameworks) to have easy access to our shared libraries so they can built the framework in the style they wish without being limited to one single implementation style.

###Available Methods
```java
	public Button findButton(By by) 
	public Checkbox findCheckbox(By by)
	public Element findElement(By by)
	public Label findLabel(By by)
	public Link findLink(By by) 
	public Listbox findListbox(By by) 
	public RadioGroup findRadioGroup(By by)
	public Textbox findTextbox(By by)     
	public WebElement findWebElement(By by)
	public Webtable findWebtable(By by) 
```
###Usability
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