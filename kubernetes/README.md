# Kubernetes

macOS のローカル Kubernetes 環境。Podman machine は 4 CPU、4 GiB メモリ、50 GiB ディスク、kind は control-plane と worker 各1台。

Podman と kind をインストールする。

```sh
brew bundle install --file=brew/optional/Brewfile
```

Podman machine がない場合は初期化し、停止中なら起動する。

```sh
podman machine list
podman machine init --cpus 4 --memory 4096 --disk-size 50 # 初回のみ
podman machine start # 停止中のみ
```

kind クラスタを作成して確認する。

```sh
KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster --name dev --config kubernetes/kind-config.yaml
kubectl get nodes --context kind-dev
```
