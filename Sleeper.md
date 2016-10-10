#Unique Methods and Overridden Methods from [Element](https://github.com/Orasi/Selenium-Java-Core/wiki/Element.java)

##selectByIndex(int index)
* Description
 * selects the radio button by it's index value
* Usage
 * driver.findRadioGroup(By.name("radio-group")).selectByIndex(2);

##getSelectedIndex()
* Description
 * Returns the index of the currently selected radio button
* Usage
 * int index = driver.findRadioGroup(By.name("radio-group")).getSelectedIndex();

##selectByOption(String option)
* Description
 * selects the radio button by it's value
* Usage
 * driver.findRadioGroup(By.name("radio-group")).selectByValue("Second option");

##getSelectedOption()
* Description
 * Returns the option of the currently selected radio button
* Usage
 * String option = driver.findRadioGroup(By.name("radio-group")).getSelectedOption();

##getNumberOfOptions()
* Description
 * Returns the number of options in the Radio Group
* Usage
 * int numberOfOptions = driver.findRadioGroup(By.name("radio-group")).getNumberOfOptions();

##getAllOptions()
* Description
 * Returns the values of all options in the Radio Group as a List of Strings
* Usage
 * List<String> valuesOfOptions = driver.findRadioGroup(By.name("radio-group")).getAllOptions();