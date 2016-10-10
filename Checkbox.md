#Unique Methods and Overridden Methods from [Element](https://github.com/Orasi/Selenium-Java-Core/wiki/Element.java)

##toggle()
* Description
 * Toggle the state of the checkbox by clicking it
* Usage
 * driver.findCheckbox(By.id("check-me")).toggle();

##jsToggle()
* Description
 * There are the rare times where Selenium cannot actually click an element for not apparent reason. Another method of clicking is using Javascript. This method will execute a javascript to click the Element.
 * As of version 1.6, it is no longer necessary to pass in the WebDriver as a parameter.
* Usage
 * driver.findCheckbox(By.id("check-me")).jsToggle()

##check()
* Description
 * Check the checkbox if it's state is unchecked. Skip action if checked
* Usage
 * driver.findCheckbox(By.id("check-me")).check();

##uncheck()
* Description
 * Uncheck the checkbox if it's state is checked. Skip action if unchecked
* Usage
 * driver.findCheckbox(By.id("uncheck-me")).uncheck();

##isChecked()
* Description
 * Returns boolean true if state is checked and false if state is unchecked
* Returns
 * boolean true/false
* Usage
 * boolean isStateChecked = driver.findCheckbox(By.id("check-me")).isChecked();