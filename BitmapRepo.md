# BitmapRepo

make bitmap repository object like
~~~java
BitmapRepo bitmapRepo = new BitmapRepo(this, GRepo.Mode.LOCAL);
~~~
Modes :Local,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>

for <b>Saving</b>:
~~~java
bitmapRepo.Save("test", YourBitmap);
~~~

for <b>Loading</b>:
~~~java
Bitmap loadedBitmap = bitmapRepo.Load("test");
~~~
for <b>removing</b>:
~~~java
bitmapRepo.Remove("test");
~~~

for get list of saved bitmaps
~~~java
List<File> files = bitmapRepo.GetAll();
~~~

for remove all saved bitmaps:(<b>be careful</b> when you are using this on EXTERNAL mode)
~~~java
bitmapRepo.RemoveAll();
~~~
