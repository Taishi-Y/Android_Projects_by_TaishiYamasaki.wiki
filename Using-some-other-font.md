```java
TextView tv = (TextView)itemView.findViewById(R.id.textView);
Typeface face= Typeface.createFromAsset(getContext().getAssets(),"fonts/england.ttf");
tv.setTypeface(face);
```