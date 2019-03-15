object DAO will save your object as .json file
make instance:
~~~java
ObjectDAO o = new ObjectDAO(this, GRepo.Mode.LOCAL);
~~~
Modes :Local,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>
save:
~~~java
o.Save("user",yourObject);
~~~        
load:
~~~java
o.Load("user",User.class);
~~~      
        
        