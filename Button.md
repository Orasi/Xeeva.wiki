#Unique Methods and Overridden Methods from [Element](https://github.com/Orasi/Selenium-Java-Core/wiki/Element.java)

##click()
* Description
 * Click the button using the default Selenium click
* Usage
 * driver.findButton(By.id("click-me")).click();

##jsClick()
* Description
 * There are the rare times where Selenium cannot actually click an element for not apparent reason. Another method of clicking is using Javascript. This method will execute a javascript to click the Element.
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findButton(By.id("click-me")).jsClick();