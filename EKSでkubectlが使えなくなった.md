## 現象

何がきっかけかはわからないが、 `kubectl` コマンドが急に使えなくなった。

cluster環境はAWS EKS。

`kubectl version` でも `kubectl get pods` とかでも以下のエラーがでる。

> Error from server (NotFound): the server could not find the requested resource

これとか

> The connection to the server localhost:8080 was refused

これ

`eksctl get cluster` は正常に動作するので、IAM認証は関与していない。

## 原因

ある日
`~/.kube/config` が壊れてしまった様子。EKS Cluster名がconfigから消えている。

壊れたというのは語弊があって、自分でkubeconfigいじった記憶がある。

再作成して解決した。

Amazon EKS Clusterに接続するためのkubeconfigを設定する

```
export KUBECONFIG=~/.kube/config-hoge
```

として別のconfigファイルを指定

```shell
aws eks update-kubeconfig --name CLUSTER
```

これで完了。

```shell
kubectl get pods
```

これで実行したところ、指定のkubeconfigを正しく参照できていなかった。

```
export KUBECONFIG=~/.kube/config-hoge
```

上のようにHOMEを示す代わりにチルダ使っているのがよくなかったっぽい。

絶対パスに変えたところ正常に動作した。