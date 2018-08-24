# ByteRepo

make byte repository object like
~~~java
ByteRepo byteRepo = new ByteRepo(this, GRepo.Mode.LOCAL);
~~~
Modes :Local,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>

for <b>Saving</b>:
~~~java
byteRepo.Save("test", YourByteArray);
~~~

for <b>Loading</b>:
~~~java
byte[] loadedByte = byteRepo.Load("test");
~~~
for <b>removing</b>:
~~~java
byteRepo.Remove("test");
~~~

for get list of saved bytes
~~~java
List<File> files = byteRepo.GetAll();
~~~

for remove all saved bytes:(<b>be careful</b> when you are using this on EXTERNAL mode)
~~~java
byteRepo.RemoveAll();
~~~
