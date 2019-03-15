make bitmap DAO object like
~~~java
BitmapDAO bitmapDAO = new BitmapDAO(this, GRepo.Mode.LOCAL);
~~~
Modes :LOCAL,EXTERNAL,CACHE<br>
local: app privete storage (user and other apps <b>can not</b> access) <br>
external: root of public storage (user and other apps <b>can</b> access)<br>
cache: files in this mode will be removed by cleaner apps<br>

for <b>Saving</b>:
~~~java
bitmapDAO.Save("test", YourBitmap);
~~~

for <b>Loading</b>:
~~~java
Bitmap loadedBitmap = bitmapDAO.Load("test");
~~~
for <b>removing</b>:
~~~java
bitmapDAO.Remove("test");
~~~

for get list of saved bitmaps
~~~java
List<File> files = bitmapDAO.GetAll();
~~~

for remove all saved bitmaps:(<b>becareful</b> when you are using this on EXTERNAL mode)
~~~java
bitmapDAO.RemoveAll();
~~~

# Async use

save:
~~~java
bitmapDAO.SaveAsync("filename", mBitmap, this, new onSaveCompleted() {
        @Override
        public void onSaveComplete() {

        }
});
~~~
load:
~~~java
bitmapDAO.LoadAsync("filename", TestActivity.this, new BitmapDAO.OnBitmapLoad() {
    @Override
    public void onBitmapLoad(final Bitmap bitmap) {
        image.setImageBitmap(bitmap);
    }
});
~~~
