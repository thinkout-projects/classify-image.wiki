# Colab上でコードを実行する

## Google Driveのマウント
1. Google Driveをマウントする。
```shell
from google.colab import drive 
drive.mount('/content/drive')
```
2. Drive上のフォルダに移動する。
```shell
%cd drive/My Drive/（任意のフォルダ）
```


## Colabで.py形式を実行する
コードセルで
```jupyter
%run main.py
```
あるいは
```jupyter
!python main.py
```
を実行  
> cf. [IPython における「%run hoge.py」と「!python hoge.py」の違い](https://qiita.com/2-propanol/items/f6f63c3f20981df2c844)


## Colab特有のルール、インフラ整備
Google colabには12hrルールと90minルール、さらには15GBルールというものがあります。
それらについては、こちらを参照して回避してください。  
> cf. [Google Colaboratory で機械学習させる際のインフラ整備 - Qiita](https://qiita.com/iZuno-K/items/453cbc023a477359f272)
