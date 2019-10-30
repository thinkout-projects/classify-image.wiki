# コードの内容について
このページではコードの説明をしています

## 依存関係図 (凡例: 親←子)
![](https://github.com/hiroki-mas-med/classify-image/wiki/images/depend.png)


## 各ファイルの内容

### main
#### Colabで出るエラー
```python=72
config.gpu_options.allow_growth = True
```
この行がメモリを必要に応じて確保するオプションらしいので、Colabで実行するときにエラーが出ているのはここが原因である可能性がある。
> cf. [TensorflowでGPUを制限・無効化する - Qiita](https://qiita.com/kikusumk3/items/907565559739376076b9)  
cf. [KerasでGPUメモリの使用量を抑える方法 - Qiita](https://qiita.com/namakemono/items/12ad8a9f6d0561929056)

#### その他
- 55~59行目くらいまで、コメントで古い関数について言及しているようだ
- `pic_mode=2`は回帰分析タスクで、違うdatasetに対して使うことを想定しているようだ。
- 86~90行目はIDG(ImageDataGenerator)するときに使うもので、動いてるらしいので触らないことにする。
- 変数`alpha`はAUCで使う。触らない
- 106~110行目はdata_augmentの操作。
- 136行目VGG16フォルダができてその中に結果がCSVとかで保存されるっぽい
- 191行目 関数`plot_hist`はlearning.pyでpyplotでLoss VS Epochの図を描いてる


### k_fold_split
層化k分割の交差検証を行っている  
訓練用データセットの偏りを無くすことが目的  
datasetフォルダ内に分割を考慮してgradeごとにcsvを作る  
> cf. [sklearnの交差検証の種類とその動作 - Qiita](https://qiita.com/merochiyo/items/54e99093050a9473a189)

datasetフォルダができた様子
![](https://cdn.discordapp.com/attachments/552452251055161365/557062948938317824/2019-03-18_13.49.07.png)

datasetフォルダの中身
![](https://cdn.discordapp.com/attachments/552452251055161365/557063254317203456/2019-03-18_13.50.17.png)


### data_augument
機械学習用に画像を整形する関数が入ってる


### utils
雑用係、フォルダ操作**とか**

- folder_create  
フォルダを作る

- folder_delete  
フォルダを消す

- ID_reading  
file名からIDを読み取る関数
    > root/00_normal/画像を見に行く。  
    > filepathのリストとtagのカテゴリー化済みのarrayが出力される。

- clopper_pearson  
auc_analysis.pyで使用(おそらく医学用の統計値)  
自分で勉強しましょう

- folder_clean  
desktop.iniを消すための関数

- split_array  
画像をうまくまわすための関数？

- list_shuffle  
listをshuffleしてます

- fpath_tag_making  
learningでlist_shuffleをつかって順番をshuffleしてます

- model_compile  
model.compile()のエイリアス  
無くても良さそう(model_load,model_deleteがあるので統一のためかも)

- model_load  
model.load_weights()のエイリアス

- model_delete  
使用済みファイルの削除？

- num_count  
folder_listのnum(訓練用データ数)をcountしてます

- read_img  
cv2でimreadしてる


### training_data
訓練用データ = trainフォルダの準備  
`@threadsafe_generator`以降の行は各自勉強してください

### validation_data
評価用データ = testフォルダの準備


### learning
モデル(dense, VGG**など**)の定義  
Kerasを使えるようになれば、書いてることがわかるようになるんだと思います  
定義されてるからそのまま使えばうごくはず

### auc_analysis
2値分類、他クラス分類に関する結果表示(csv出力もする)
