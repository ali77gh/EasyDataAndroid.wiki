object DAO will save your object as .json file
make instance:
~~~java
ObjectDAO o = new ObjectDAO(this, GRepo.Mode.LOCAL);
~~~
save:
~~~java
o.Save("user",yourObject);
~~~        
load:
~~~java
o.Load("user",User.class);
~~~      
        
        