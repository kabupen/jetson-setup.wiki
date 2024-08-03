## 環境構築

Jetson は arm64 のアーキテクチャなので通常の通りではGPUに対応したpytorchはインストールできない。まず公式ページから専用のwheelをダウンロードする

- https://docs.nvidia.com/deeplearning/frameworks/install-pytorch-jetson-platform/index.html#overview__section_orin


### LLaVA

普通のインストール方法は

```
pip install -e .
```

なのだが、このまま進めてしまうと、pytorch が普通にpipで入ってしまうため　GPU 推論ができなくなる。