```py
@Block  
def handler(cell: objc_id, indexPath: objc_id, item: objc_id) -> None:  
    # セルの設定処理  
    ...  
    
```

型は`objc_id` なんだ。handler 内で引数に触りたい時は、一度`ObjCInstance` でラップする？