# StringRepo

make string repository object like
~~~java
StringRepo stringRepo = new StringRepo(this, GRepo.Mode.LOCAL);
~~~
Modes :Local,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>

for <b>Saving</b>:
~~~java
stringRepo.Save("test", YourString);
~~~

for <b>Loading</b>:
~~~java
String loadedString = stringRepo.Load("test");
~~~
for <b>removing</b>:
~~~java
stringRepo.Remove("test");
~~~

for get list of saved strings
~~~java
List<File> files = stringRepo.GetAll();
~~~

for remove all saved strings:(<b>be careful</b> when you are using this on EXTERNAL mode)
~~~java
stringRepo.RemoveAll();
~~~
