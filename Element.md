#Unique Methods 
 * Will not list methods that exist from WebElement. All methods listed here are also accessible in all other interfaces

##jsClick()
* Description
 * There are the rare times where Selenium cannot actually click an element for not apparent reason. Another method of clicking is using Javascript. This method will execute a javascript to click the Element.
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("click-me")).jsClick();

##focus()
* Description
 * Draws the focus to an object using Selenium Actions
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("click-me")).focus();

##focusClick()
* Description
 * Draws the focus to an object using Selenium Actions, then click that object
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("click-me")).focusClick();

##highlight()
* Description
 * Draws a red rectangle around the object. Mainly used for debugging
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("click-me")).highlight();

##scrollIntoView()
* Description
 * Will scroll to an element if element is not in the viewport
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("click-me")).scrollIntoView();

##getAllAttributes()
* Description
 * Returns an ArrayList of all the attributes and their values
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("click-me")).getAllAttributes();

##syncPresent()
* Description
 *Wait until the element is present in the DOM. Will loop for the time out defined in the drivers implicitWait. If element is not present within the time, throw an error
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncPresent();

##syncPresent(int timeoutInSeconds, boolean errorIfNotFound)
* Description
 * Wait until the element is present in the DOM. Will loop for the time out defined in In parameter. If element is not present within the time, throw an error if defined in parameter
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncPresent(10, false);

##syncVisible()
* Description
 * Wait until the element is visible on the screen. Requirements are the element need to have a height, width greater than zero along with an x and y coordinate greater than zero. Will loop for the time out defined in the drivers implicitWait. If element is not visible within the time, throw an error
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncVisible();

##syncVisible(int timeoutInSeconds, boolean errorIfNotFound)
* Description
 * Wait until the element is visible on the screen. Requirements are the element need to have a height, width greater than zero along with an x and y coordinate greater than zero. If element is not visible within the time, throw an error if defined in parameter
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncVisible(10, false);

##syncHidden()
* Description
 * Wait until the element is not visible on the screen. Requirements are the element need to have a height and width that equals zero or an x and y coordinate equals zero. Will loop for the time out defined in the drivers implicitWait. If element is not hidden within the time, throw an error
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncHidden();

##syncHidden(int timeoutInSeconds, boolean errorIfNotFound)
* Description
 * Wait until the element is not visible on the screen. Requirements are the element need to have a height and width that equals zero or an x and y coordinate equals zero. If element is not hidden within the time, throw an error if defined in parameter
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncHidden(10, false);

##syncEnabled()
* Description
 * Wait until the element is enabled. Will loop for the time out defined in the drivers implicitWait. If element is not enabled within the time, throw an error
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncEnabled();

##syncEnabled(int timeoutInSeconds, boolean errorIfNotFound)
* Description
 * Wait until the element is enabled. If element is not enabledwithin the time, throw an error if defined in parameter
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncEnabled(10, false);

##syncTextInElement(String text)
* Description
 * Wait until the text in an element is found. Will loop for the time out defined in the drivers implicitWait. If element text is not found within the time, throw an error
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncEnabled();

##syncTextInElement(String text, int timeoutInSeconds, boolean errorIfNotFound)
* Description
 * Wait until the text in an element is found. If element text is not found within the time, throw an error if defined in parameter
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findElement(By.id("find-me")).syncEnabled("text", 10, false);