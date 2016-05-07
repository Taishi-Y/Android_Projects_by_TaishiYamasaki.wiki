This is the simplest CustomListViewAdapter.
Yelp client library2.0 is using retrofit2, jackson.
I hope this snippet help me when I create RESTful client Android app.

```java
package me.taishi_y.yelpapi;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseAdapter;
import android.widget.TextView;

import com.yelp.clientlib.entities.Business;

import java.util.ArrayList;

/**
 * Created by yamasakitaishi on 2016/05/06.
 */
public class PlaceListAdapter extends BaseAdapter {

    Context context;
    LayoutInflater layoutInflater = null;
    ArrayList<Business> businessList;

    public PlaceListAdapter(Context context, ArrayList<Business> businesses) {
        this.businessList = businesses;
        this.context = context;
        this.layoutInflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
    }


    @Override
    public int getCount() {
       return businessList.size();
    }

    @Override
    public Object getItem(int position) {
        return businessList.get(position);
    }

    @Override
    public long getItemId(int position) {
        return 0;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        MyViewHolder myViewHolder;

        if (convertView == null) {
            convertView = layoutInflater.inflate(R.layout.row_place, parent, false);
            myViewHolder = new MyViewHolder(convertView);
            convertView.setTag(myViewHolder);
        } else {
            myViewHolder = (MyViewHolder) convertView.getTag();
        }

        //Hint↓
        //http://www.pcsalt.com/android/listview-using-baseadapter-android/
        //http://stackoverflow.com/questions/33357595/how-to-display-json-data-in-listview-with-retrofit-2

        myViewHolder.tvName.setText(((Business) getItem(position)).name());
        myViewHolder.tvNumber.setText(((Business) getItem(position)).phone());


        return convertView;
    }

    private class MyViewHolder {
        TextView tvName, tvNumber;
        //if you want to use ImageView, you can just put it here.
        //ImageView ivIcon;

        public MyViewHolder(View item) {
            tvName = (TextView) item.findViewById(R.id.tvName);
            tvNumber = (TextView) item.findViewById(R.id.tvNumber);
            //ivIcon = (ImageView) item.findViewById(R.id.ivIcon);
        }
    }
}

```