make byte DAO object like
~~~java
ByteDAO byteDAO = new ByteDAO(this, GRepo.Mode.LOCAL);
~~~
Modes :LOCAL,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>

for <b>Saving</b>:
~~~java
byteDAO.Save("test", YourByteArray);
~~~

for <b>Loading</b>:
~~~java
byte[] loadedByte = byteDAO.Load("test");
~~~
for <b>removing</b>:
~~~java
byteDAO.Remove("test");
~~~

for get list of saved bytes
~~~java
List<File> files = byteDAO.GetAll();
~~~

for remove all saved bytes:(<b>be careful</b> when you are using this on EXTERNAL mode)
~~~java
byteDAO.RemoveAll();
~~~
