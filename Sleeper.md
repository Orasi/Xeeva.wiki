The Sleeper class only exists to make the Thread.sleep method easier to use. In order to pause the script for a short amount of time, by default you use the Thread.sleep(long millis) and pass in the amount of milliseconds to wait. In addition, you must also surround the Thread.sleep with a Try...Catch block or make your method throw a InterruptedException exception. So the Thread.sleep has now become this.
```java 
try {
 Thread.sleep(1000);
} catch (InterruptedException e) {
 // TODO Auto-generated catch block
 e.printStackTrace();
}
```

This quickly clutters your code if for some reason you must constantly call pause your script.

In order to clean this up, Sleeper was created. Like the Thread class, the only method is sleep(long millis). The big difference is Sleeper.sleep does not require the Try...Catch block. This is because Sleeper.sleep calls Thread.sleep and keeps the Try...Catch block within itself. This means the above code become this:
```java 
Sleeper.sleep(1000);
```
Now neither Try...Catch blocks nor throwing exceptions are required.