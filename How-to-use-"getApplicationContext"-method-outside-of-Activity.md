AndroidManifest.xml
```xml
<application
        android:name="me.taishi_y.hogehoge.MyApplication">
```



MyApplication.java
```java
public class MyApplication extends Application {
    private static Context mContext;

    public void onCreate(){
        super.onCreate();
        this.mContext = this;
    }

    public static Context getContext(){
        return mContext;
    }

    public static Context getAppContext() {
        return MyApplication.mContext;
    }
}

```