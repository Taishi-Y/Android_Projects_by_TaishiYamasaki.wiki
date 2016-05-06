
```java:AlertDialog
public void alert (){
        // 確認ダイアログの生成
        AlertDialog.Builder alertDlg = new AlertDialog.Builder(getContext());
        alertDlg.setTitle("Titleですよ~");
        alertDlg.setMessage("Do you want to be a Sensei?(teacher)");
        alertDlg.setPositiveButton(
                "Sure!",
                new DialogInterface.OnClickListener() {
                    public void onClick(DialogInterface dialog, int which) {
                        // OK ボタンクリック処理

                    }
                });
        alertDlg.setNegativeButton(
                "not now...",
                new DialogInterface.OnClickListener() {
                    public void onClick(DialogInterface dialog, int which) {
                        // Cancel ボタンクリック処理
                    }
                });

        // 表示
        alertDlg.create().show();
    }
```

