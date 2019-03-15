safe box will encrypt your data and write it to a file in Local storage of your app<br> 
generate key
~~~java
String key = DeviceKeyGenerator.Generate(this);// or you can generate key in your way
~~~
make instance of safe box
~~~java
SafeBox safeBox = new SafeBox(this,key);
~~~


save
~~~java
safeBox.Save("password","myPassword");
~~~
Load
~~~java
safeBox.Load("password");
~~~