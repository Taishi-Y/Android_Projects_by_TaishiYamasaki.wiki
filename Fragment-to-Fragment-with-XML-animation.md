```java
Bundle bundle = new Bundle();
                bundle.putString("ID", id);
                bundle.putString("VIDEOPATH",videoPath);


                FragmentManager manager = getFragmentManager();
                FragmentTransaction transaction = manager.beginTransaction();
                //animation
                transaction.setCustomAnimations(R.anim.slide_in_from_right,R.anim.slide_out_to_left,R.anim.slide_in_from_left,R.anim.slide_out_to_right);
                VideoFragment fragment = new VideoFragment();
                fragment.setArguments(bundle);
                transaction.replace(R.id.container_learn, fragment);
                transaction.addToBackStack(null);//前のfragmentへもどるのに必要
                transaction.commit();
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:duration="1000"
        android:fromXDelta="-100%"
        android:toXDelta="0" />
    <!--<alpha-->
    <!--android:duration="400"-->
    <!--android:fromAlpha="0.0"-->
    <!--android:toAlpha="1.0" />-->
</set>
```
fromXDelta: -100% ~ 100%
toXDelta: -100% ~ 100%