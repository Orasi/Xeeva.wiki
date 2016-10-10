#Unique Methods and Overridden Methods from [Element](https://github.com/Orasi/Selenium-Java-Core/wiki/Element.java)

##select(String text)
* Description
 * Select the option in the listbox by matching the visible text of parameter passed in. If no match is found, return all options in error message
* Parameter
 * String text - The visible text of the option to select
* Usage
 * driver.findListbox(By.id("select-me")).select("First Option");

##selectValue(String value)
* Description
 * Method added in version 1.6
 * Select the option in the listbox by matching the html value of parameter passed in. If no match is found, return all value options in error message
* Parameter
 * String text - The html value of the option to select
* Usage
 * driver.findListbox(By.id("select-me")).select("first");

##deselectAll()
* Description
 * Unselect all selected options
* Returns
 * List of WebElements 
* Usage
 * driver.findListbox(By.id("deselect-me")).deselectAll();

##isSelected(String text)
* Description
 * Find the first selected option and return it
* Return
 * Boolean true/false
* Usage
 * boolean isOptionSelected = driver.findListbox(By.id("select-me")).isSelected("First Option");

##deselectByVisibleText(String text)
* Description
 * Unselect selected option by its visible text
* Usage
 * driver.findListbox(By.id("deselect-me")).deselectByVisibleText("First Option");

##getFirstSelectedOption()
* Description
 * Find the first selected option and return it
* Return
 * Return the first selected option as a WebElement
* Usage
 * WebElement selectedOption = driver.findListbox(By.id("select-me")).getFirstSelectedOption();

##getOptions()
* Description
 * Get a List of all options as WebElements
* Usage
 * List<WebElement> options = driver.findListbox(By.id("select-me")).getOptions();

##getAllSelectedOptions()
* Description
 * Find all the selected option and return them
* Return
 * Return the selected options as a List of WebElements
* Usage
 * List<WebElement> allSelectedOptions = driver.findListbox(By.id("select-me")).getAllSelectedOptions();

##isMultiple()
* Description
 * Determine if select field is a single select or multiple select
* Return
 * Boolean true/false
* Usage
 * boolean isMultiOption = driver.findListbox(By.id("select-me")).isMultiple();
