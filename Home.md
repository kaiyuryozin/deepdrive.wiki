Welcome to the deepdrive wiki!

# [Deepdrive]()
* [Simulator requirements]()  
* [Optional - baseline agent requirements]()  
* [Install]()  
  * 　[Linux]()  
  * 　[Windows]()  
  * 　[Cloud]()  
* [Usage]()  
* [Benchmark]()  
* [Dataset]()  
* [Frame rate issues on Linux]()  
* [Tensorflow install tips]()  
* [OpenGL]()  
* [Citing]()  
* [Thanks]()  
  
  
  


# [Simulator requirements]()  

* Linux or Windows
* Python 3.5+ (Recommend Miniconda for Windows)
* 3GB disk space
* 8GB RAM

# [Optional - baseline agent requirements]()  

* CUDA capable GPU (tested and developed on 970, 1070, and 1060's)
* Tensorflow 1.1+ [See Tensorflow install tips](https://github.com/deepdrive/deepdrive#tensorflow-install-tips)

# [Install]()  

```
git clone https://github.com/deepdrive/deepdrive
cd deepdrive
```

## 　[Linux]()  

```
python install.py
```

## 　[Windows]()  

使用するPythonがあなたのPATHにあることを確認してください。

> ヒント：ConemuをWindowsターミナルに使用することを強くお勧めします

```
python install.py
```

## 　[Cloud]()  

すでにTensorflowがインストールされているPaperspaceのML-in-a-Box Linuxパブリックテンプレートをテストしました。
```
python install.py
```
問題が発生した場合は、Unrealがいくつかの前提条件（つまり、Paperspace Parsec WindowsボックスにDirectXをインストールする必要がある）をインストールする必要があるため、simを直接起動してみてください。 Unreal simバイナリのデフォルトの場所は、`Deepdrive/sim`のユーザディレクトリにあります。

# [Usage]()  
# [Benchmark]()  
# [Dataset]()  
# [Frame rate issues on Linux]()  
# [Tensorflow install tips]()  
# [OpenGL]()  
# [Citing]()  
# [Thanks]()  