# Tensorflow - 02 Download and Setup

https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html

## 必要条件

TensorFlow PythonのAPIは、Python 2.7とPython 3.3+をサポートしています。


## インストール方法

### インストールPIP

おそらく以前にインストールしたPythonパッケージをアップグレードし、
マシンにTensorFlowをインストールします。
あなたのマシン上の既存のPythonプログラムに影響を与える可能性があります。


### virtualenvのインストール

お使いのマシン上の既存のPythonプログラムに影響を与えていない、
独自のディレクトリにTensorFlowをインストールします。


### Anacondaはインストール

アナコンダPythonディストリビューションを実行している人のため、
独自の環境でTensorFlowをインストールします。
あなたのマシン上の既存のPythonプログラムには影響を与えません。


### ドッキングウィンドウはインストール

お使いのマシン上の他のすべてのプログラムから分離された
ドッキングウィンドウのコンテナで実行TensorFlow。


### ソースからのインストール

あなたはピップを使用してインストールピップホイールを構築することにより、
TensorFlowをインストールします。



## virtualenvのインストール

https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#virtualenv-installation

### 手順

- ピップとvirtualenvのをインストール。
- virtualenvの環境を作成。
- virtualenvの環境をアクティブにし、その中にTensorFlowをインストール。
- あなたはvirtualenvの環境にあなたがTensorFlowを使用するたびに
アクティブになりますインストールした後。

#### ピップとvirtualenvのをインストール


```
# Mac OS X
$ sudo easy_install pip
$ sudo pip install --upgrade virtualenv
```


#### ディレクトリ内のvirtualenvの環境を作成
~/tensorflow：

```
$ virtualenv --system-site-packages ~/tensorflow
```

--

#### TensorFlowをアクティブにします

```
$ source ~/tensorflow/bin/activate
(tensorflow)$  # Your prompt should change
```

#### TensorFlowから抜け出す
```
(tensorflow)$ deactivate

$  # Your prompt should change back
```


#### 再度virtualenvの環境を有効にしてTensorFlow使用する
```
$ source ~/tensorflow/bin/activate
```

--


#### インストールする適切なバイナリを選択

```
# Mac OS X, CPU only, Python 2.7:
(tensorflow)$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-0.10.0rc0-py2-none-any.whl
```

#### TensorFlowをインストール
```
# Python 2
(tensorflow)$ pip install --upgrade $TF_BINARY_URL
```
