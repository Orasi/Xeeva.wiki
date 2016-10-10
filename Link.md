#Unique Methods and Overridden Methods from [Element](https://github.com/Orasi/Selenium-Java-Core/wiki/Element.java)

##click()
* Description
 * Click the link using the default Selenium click
* Usage
 * driver.findLink(By.id("click-me")).click();

##jsClick()
* Description
 * There are the rare times where Selenium cannot actually click an element for not apparent reason. Another method of clicking is using Javascript. This method will execute a javascript to click the Element.
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findLink(By.id("click-me")).jsClick();

##getURL()
* Description
 * Get the "href" html element that contains the link URL it will navigate to
* Returns
 * String of href value of element
* Usage
 * String navigateTo = driver.findLink(By.id("click-me")).getURL();