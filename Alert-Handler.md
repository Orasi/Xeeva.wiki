#Description
Whenever an alert appears in the browser, it must be handled differently. You need to tell the driver to switch to the alert, handle it, then move back to your webpage. In code, it looks like this.

```java
WebDriverWait wait = new WebDriverWait(driver, timeout);
wait.until(ExpectedConditions.alertIsPresent());    	        
driver.switchTo().alert().accept();
driver.switchTo().defaultContent();
```

Since you want to ensure the alert exists before you switch to it, you want to use the ExpectedConditions.alertIsPresent() to halt your script and wait for the alert. If the alert is not be present when you try to switch to it, it results in an exception and fails your test. 

To help alleviate this, the [AlertHandler](https://github.com/Orasi/Selenium-Java-Core/blob/master/src/main/java/com/orasi/utils/AlertHandler.java) was created. 

#Using AlertHandler
The AlertHandler has three static methods ( the methods can be called without creating an AlertHandler object).

* isAlertPresent(WebDriver driver, int timeout) - Uses WebDriverWait and ExpectedConditions to determine if an alert is present during a given time in seconds. If time passes and no alert is found, method will return false. If the alert appears during the given timeframe, then true is returned.

* handleAlert(WebDriver driver, int timeout) - Using the isAlertPresent() from above, if an alert were to appear, then this code will automatically switch to the alert, close it, and swap back to the browser.

* handleAllAlerts(WebDriver driver, int timeout) - The same as handleAlert above, but it will loop until it cannot find any more alerts within the time given. 
 * **Known bug** Use handleAllAlerts() at your own discretion. As the code currently is, if alerts never stop appearing, then your script will constantly loop and close them. The option is there to handle multiple pop ups in a single go, but it is better to handle them individually.

Now, instead the four lines of code, you can simply handle the alert with below.
```java
AlertHandler.handleAlert(driver, 3);
```
The script will wait for three seconds for an alert to appear. If an alert appear, then  it will be closed. If an alert does not appear after 3 seconds, the script simply moves on. 