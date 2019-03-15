make string DAO object like
~~~java
StringDAO stringDAO = new StringDAO(this, GRepo.Mode.LOCAL);
~~~
Modes :Local,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>

for <b>Saving</b>:
~~~java
stringDAO.Save("test", YourString);
~~~

for <b>Loading</b>:
~~~java
String loadedString = stringDAO.Load("test");
~~~
for <b>removing</b>:
~~~java
stringDAO.Remove("test");
~~~

for get list of saved strings
~~~java
List<File> files = stringDAO.GetAll();
~~~

for remove all saved strings:(<b>be careful</b> when you are using this on EXTERNAL mode)
~~~java
stringDAO.RemoveAll();
~~~
