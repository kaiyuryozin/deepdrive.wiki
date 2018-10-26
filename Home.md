Welcome to the deepdrive wiki!

[Deepdrive]()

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
* Tensorflow 1.1+ [See Tensorflow install tips](https://github.com/kaiyuryozin/deepdrive/wiki/%E6%9C%AC%E6%96%87#tensorflow-install-tips)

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

すでにTensorflowがインストールされているPaperspaceのML-in-a-Box Linuxパブリックテンプレートでテストしました。
```
python install.py
```
問題が発生した場合は、Unrealがいくつかの前提条件（つまり、Paperspace Parsec WindowsボックスにDirectXをインストールする必要がある）をインストールする必要があるため、simを直接起動してみてください。 Unreal simバイナリのデフォルトの場所は、`Deepdrive/sim`のユーザディレクトリにあります。

# [Usage]()  

> PyCharmにいる場合は、Settings > Tools > Python Scientific > Show Plots windowでプロットを表示で`SciView`を無効にしてください。  

**Run** the baseline agent  
```
python main.py --baseline --experiment-name my-baseline-test
```

**Run** in-game path follower
```
python main.py --path-follower --experiment-name my-path-follower-test
```

**Record** training data for imitation learning/behavioral cloning
```
python main.py --record --record-recovery-from-random-actions
```

**Train** on recorded data
```
python main.py --train
```

**Train** on the same dataset we used
Grab the [dataset](https://github.com/deepdrive/deepdrive#dataset)
```
python main.py --train --recording-dir <the-directory-with-the-dataset>
```

**Change cameras** to one of the rigs in `camera_config.py`
```
python main.py --camera-rigs="three_cam_rig"
```
# [Key binds]()

* <kbd>Esc</kbd> - Pause  
* <kbd>Alt</kbd>+<kbd>Tab</kbd> - Control other windows*  
* <kbd>;</kbd> - Toggle FPS  
* <kbd>m</kbd> - Toggle manual driving (control the car yourself)
* <kbd>1</kbd> - Chase cam
* <kbd>2</kbd> - Orbit (side) cam
* <kbd>3</kbd> - Hood cam
* <kbd>4</kbd> - Free cam (use WASD to fly)
* WASD or Up, Down, Left Right - steer / throttle
* <kbd>Space</kbd> - Handbrake
* <kbd>Shift</kbd> - Nitro
* <kbd>H</kbd> - Horn
* <kbd>L</kbd> - Light
* <kbd>R</kbd> - Reset
* <kbd>E</kbd> - Gear Up
* <kbd>Q</kbd> - Gear down
* <kbd>Z</kbd> - Show mouse
* </kbd><kbd> - Unreal console (first press releases game input capture)

# [Benchmark]()  

# [Dataset]()  

エージェントに続く「オラクル」経路のカメラ、奥行き、ステアリング、スロットル、およびブレーキの100GB（8.2時間駆動）。
ノーマル、ワイド、セミ・トラックの3つのカメラ間で回転します。各カメラの初めにランダムなカメラの内的/外因的な摂動があります。
これにより、ベンチマークでのパフォーマンスが3倍向上しました。
また、以前のバージョンのDeepdriveと同様に、DAggerを使用してコース修正データを収集します。

* [AWS CLI](https://github.com/aws/aws-cli)を入手する
* 104GBの空き容量があることを確認する
* Windows（Unreal PIE + Unrealパッケージ）とLinux +可変カメラと修正アクション録画（--recordで生成）の混合データセットのデータセットをダウンロードしてください。
```
cd <the-directory-you-want>
aws --no-sign-request --region=us-west-1 s3 sync s3://deepdrive/data/baseline .
```
Tensorboardのトレーニングセッションをチェックしたい場合は、ここに13GBのtfeventsファイルをダウンロードし、解凍して実行してください
```
tensorboard --logdir <your-unzipped-baseline_tensorflow_train_and_eval>
```

# [Frame rate issues on Linux]()  

Linuxでフレームレートが低い場合は、OpenGLドライバを含むNVIDIAのディスプレイドライバをインストールする必要があります。 ベースラインエージェントを実行するために必要なバージョンをバンドルするCUDAでこれらをインストールすることをお勧めします。 また、ラップトップをプラグインするようにしてください。 CUDAがインストールされている場合は、OpenGLのテストにスキップしてください。

# [Tensorflow install tips]()  

インストールするリリース（GitHubのウェブサイトではない）のためにGitHubのTensorflow命令を使用してください。つまり、最新のものです。したがって、v1.6.0ではhttps://github.com/tensorflow/tensorflow/blob/v1を使用します。 6.0 / tensorflow / docs_src / install。
Tensorflow命令で指定されているCUDA / cuDNNメジャーとマイナーバージョンをインストールしてください。 すなわちCUDA 9.0 / cuDNN 7.0。 NVIDIAの最新バージョンより古いかもしれません。 CUDAのすべてのリリースがここにあります。
このガイドで言及されているUbuntuのパッケージ化されたインストール、つまりdeb [local]を使用してください
あなたが危険を感じていてrunfileメソッドを使用している場合は、Ubuntuを使用している場合、Nouveauドライバを無効にする方法に関するNVIDIAの指示に必ず従ってください。

# [OpenGL]()  

glxinfo | grep OpenGLは次のようなものを返します。
```
OpenGL vendor string: NVIDIA Corporation
OpenGL renderer string: GeForce GTX 980/PCIe/SSE2
OpenGL core profile version string: 4.5.0 NVIDIA 384.90
OpenGL core profile shading language version string: 4.50 NVIDIA
OpenGL core profile context flags: (none)
OpenGL core profile profile mask: core profile
OpenGL core profile extensions:
OpenGL version string: 4.5.0 NVIDIA 384.90
OpenGL shading language version string: 4.50 NVIDIA
OpenGL context flags: (none)
OpenGL profile mask: (none)
OpenGL extensions:
OpenGL ES profile version string: OpenGL ES 3.2 NVIDIA 384.90
OpenGL ES profile shading language version string: OpenGL ES GLSL ES 3.20
OpenGL ES profile extensions:
```
NVIDIAのOpenGLとnvidia-smiのようなツールが動作するためには、BIOSでセキュアブートを無効にする必要があります。 これはDeepdrive特有のものではなく、むしろUbuntuのNVIDIAドライバの一般的な要件です。

# [Citing]()  
Bibtex
```
@misc{craig_quiter_2018_1248998,
  author       = {Craig Quiter and
                  Maik Ernst},
  title        = {deepdrive/deepdrive: 2.0},
  month        = mar,
  year         = 2018,
  doi          = {10.5281/zenodo.1248998},
  url          = {https://doi.org/10.5281/zenodo.1248998}
}
``` 
# [Development]()

PyCharmでテストを実行するには、File | 設定| ツール| Python統合ツールを開き、デフォルトのテストランナーをpy.testに変更します。

# [Thanks]()  

