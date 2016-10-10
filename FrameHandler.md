#A quick review on what a frame is
##Basics
Frames are used to display multiple html pages in the same browser window. Each frame contains its own html DOM. In order    for the WebDriver to interact with an element inside of a frame, you must explicitly navigate to that frame first before. To help better illustrate, in a separate tab, open this link. http://orasi.github.io/Selenium-Java-Core/sites/unitTests/orasi/utils/frameHandler.html

![Webpage](https://github.com/Orasi/Selenium-Java-Core/blob/gh-pages/images/wiki/utils/frameHandler/frameHandlerSite.PNG)

Looking at the pages source by right clicking and selecting "View Page Source", we see this.

![Main DOM view](https://github.com/Orasi/Selenium-Java-Core/blob/gh-pages/images/wiki/utils/frameHandler/mainDOM.PNG)

This is what the WebDriver will see. The WebDriver will not see any other elements than what is on the screenshot. as mentioned prior, you must to the driver to navigate to the frame, in which it will then see that frames source. So lets say we navigate to frame with the name "menu_page" which contains the three links for Google, Microsoft, and BBC News. Looking at the pages source, here is what we see.

![Menu DOM view](https://github.com/Orasi/Selenium-Java-Core/blob/gh-pages/images/wiki/utils/frameHandler/menuPageDOM.PNG)

Now the driver can see the three links and interact with them. Once we click a link like BBC News, it's webpage will appear in another frame. Like before, we would need to navigate to that frame from the main level in order to interact with it. But notice that the html DOM we were in at the main level before is no longer present. In order to get back to the main level, we must tell the driver to navigate back. From there we can navigate to the other frame.

##Advanced
There are some sites that will nest their frames, so you can have a frame inside of a frame inside of a frame and so on. For the unit test site, there is a second frameset inside of the main_page area. You may have to refresh the screen if you clicked a link, this clears those frames.

![Nested Frames](https://github.com/Orasi/Selenium-Java-Core/blob/gh-pages/images/wiki/utils/frameHandler/nestedFrames.PNG)

Inside of the *main_page* frame, there are frames with the names of *main_frame1* and *main_frame2*. If the WebDriver is needs to click the highlighted button with id *button_frame1* and it is currently at the default context (top level of the DOM), then we need to navigate down *main_frame1* and interact with it. The difficult part is, the WebDriver cannot see *main_frame1*, it must first navigate to the *main_page* frame, then navigate again to the *main_frame1* before it can see that button.

#Description of FrameHandler
The straight forward of swapping to frame is the following command.
```java
driver.switchTo().frame(frameName);
```
This looks for a frame in the current source. To move back to the previous frame, you use the following.
```java
driver.switchTo().parentFrame();
```
This navigates one frame up. Or to move back to the main DOM context.
```java
driver.switchTo().defaultContent();
```

To be safe, one would want to wait to ensure the frame actually exists before attempting to switch to it
```java
WebDriverWait wait = new WebDriverWait(driver,10);
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(frameName);
```

While this is easy to use, sometimes there is a need to navigate out of one frame in order to move into another or move several frames deep. To help with this FrameHandler was created.

#Using FrameHandler
* getCurrentFrameName(WebDriver driver) - Returns the name of the current frame the driver is in. Returns null if no name is found.

* moveToDefaultContext(WebDriver driver) - Simply moves the driver to the top of the DOM like driver.switchTo().defaultContent();

* moveToParentFrame(WebDriver driver) - Simply moves the driver to the frame above it like driver.switchTo().parentFrame()

* moveToSiblingFrame(WebDriver driver, String frameName) - Will move the driver to the frames parent, then attempt to navigate to another frame at the same level as the parent using that frames name.

* moveToSiblingFrame(WebDriver driver, By byFrameLocator) - Will move the driver to the frames parent, then attempt to navigate to another frame at the same level as the parent using that frames By locator.

* moveToChildFrame(WebDriver driver, String frameName) - Will attempt to move to a frame inside of the current context using the frames name.

* moveToChildFrame(WebDriver driver, By byFrameLocator) - Will attempt to move to a frame inside of the current context using the frames By locator.

* moveToChildFrame(WebDriver driver, String[] frameName) - Will attempt to ve to a frame inside of the current context using the frames first name found in the array. After navigation, it will look for the next frame name in the array and continue to navigate until the end of the array.

* moveToChildFrame(WebDriver driver, By[] frameName) - Will attempt to ve to a frame inside of the current context using the frames first By locator found in the array. After navigation, it will look for the next frame name in the array and continue to navigate until the end of the array.

* Usage example
From the example above, if the driver were at the top of the DOM and it needed to navigate two frames in order to click a button, we could do this in one of two ways with FrameHandler.

```java
FrameHandler.moveToChildFrame(driver, "main_page");
FrameHandler.moveToChildFrame(driver, "main_frame1");
driver.findElement(By.id("button_frame1")).click();

//Or

FrameHandler.moveToChildFrame(driver, new String[] { "main_page", "main_frame1" });
driver.findElement(By.id("button_frame1")).click();
```