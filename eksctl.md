## Create cluster

```shell
eksctl create cluster -f cluster.yaml
```

cluster.yaml

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: k8s-branch-deploy
  region: ap-northeast-1

nodeGroups:
  - name: ng-1
    instanceType: t3.medium
    desiredCapacity: 2
```

Cloud Formationを利用して作成される。

`~/.kube/config` には色々と追記される。

>Once you have created a cluster, you will find that cluster credentials were added in ~/.kube/config. If you have kubectl v1.10.x as well as aws-iam-authenticator commands in your PATH, you should be able to use kubectl. You will need to make sure to use the same AWS API credentials for this also. Check EKS docs for instructions. If you installed eksctl via Homebrew, you should have all of these dependencies installed already.

作成完了までは結構時間かかる。

以下インタラクティブに作ることができる。

```shell
eksctl create cluster
```

cluster名は適当に名付けられ、設定値はデフォルトのものが使われる

defaults:

- 2x m5.large nodes (this instance type suits most common use-cases, and is good value for money)
- use official AWS EKS AMI
- us-west-2 region
- dedicated VPC (check your quotas)
- using static AMI resolver

デフォルトだと、インスタンスタイプがかなりでかいので注意。

## Delete Cluster

```shell
eksctl delete cluster --name=<name> [--region=<region>]
```