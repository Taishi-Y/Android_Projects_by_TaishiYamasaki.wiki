sample xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android" >

    <!--<solid android:color="@color/colorPrimary" />-->
    <!--<solid android:color="@color/colorPrimary" />-->

    <solid android:color="#80F44336" />
    <padding android:left="16dp"
        android:top="16dp"
        android:right="16dp"
        android:bottom="16dp" />

    <!--<stroke-->
        <!--android:width="3dp"-->
        <!--android:color="#fd0261" ></stroke>-->
    <corners android:radius="16dp" />
</shape>


```



```java
Toast toast = Toast.makeText(getContext(), "不正解。動画を見直しましょう！", Toast.LENGTH_SHORT);
                            View view = toast.getView();
                            view.setBackgroundResource(R.drawable.toast_background_color);
                            toast.show();
```