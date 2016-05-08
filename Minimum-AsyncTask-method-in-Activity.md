JSOUP with AsyncTask

[JSOUP cookbook](https://jsoup.org/cookbook/extracting-data/selector-syntax)
[AsyncTaskを使った非同期処理のきほん](http://dev.classmethod.jp/smartphone/android/asynctask/)
[JSOUPを使ってHTMLをパースする](http://techbooster.org/android/mashup/13635/)

> ■AsyncTaskに用意されている主なメソッド

##### onPreExecute()

doInBackgroundメソッドの実行前にメインスレッドで実行されます。

非同期処理前に何か処理を行いたい時などに使うことができます。

##### doInBackground()
メインスレッドとは別のスレッドで実行されます。
非同期で処理したい内容を記述します。 このメソッドだけは必ず実装する必要があります。

##### onProgressUpdate()
メインスレッドで実行されます。
非同期処理の進行状況をプログレスバーで 表示したい時などに使うことができます。
##### onPostExecute()
doInBackgroundメソッドの実行後にメインスレッドで実行されます。
doInBackgroundメソッドの戻り値をこのメソッドの引数として受け取り、
その結果を画面に反映させることができます。


実行順は以下になります。
1. onPreExecute()
2. doInBackground()
3. onProgressUpdate() ※doInBackground()で、publishProgress()が呼ばれた場合に処理されます。
4. onPostExecute()

##### ■AsyncTaskの使い方
AsyncTaskを継承するクラスを作成する。
doInBackgroundメソッドを実装する。他にもメソッドは用意されていますが、必ず実装しなければならないメソッドはdoInBackgroundメソッドです。
このメソッド中で非同期で行いたい処理を記述します。注意点として、doInBackgroundメソッドから画面を操作しようとすると例外が発生します。
メインスレッドで、①のクラスをインスタンス化し、executeメソッドを呼びます。

sample method
```java

Document document;
Elements getTitle,getArticle;


private void taskExe(){

        AsyncTask<Void, Void, Void> task = new AsyncTask<Void, Void, Void>(){
            @Override
            protected Void doInBackground(Void... params) {

                try {
                    document = Jsoup.connect(url).get();
                    getTitle = document.getElementsByTag("title");
                    getArticle = document.select("div.phase1_texts");
                    // div with class=masthead
                    // こちらでもtitleを取得できる
                    // String title = document.title();
                    Log.i("title",getTitle.toString());
                    Log.i("naiyou",getArticle.toString());
                    //↓UIに関する処理はonPostExecute()内で行う
                    //tv.setText(title.toString());
                } catch (IOException e) {
                    e.printStackTrace();
                }
                return null;
            }

            @Override
            protected void onPostExecute(Void result){
                tv.setText(getArticle.toString());
            }
        };
        task.execute();
    }
```