一度入力すればセッション切れるまでは聞かないで欲しい。

## Refs

- [\[アップデート\]EKSを使う際にaws\-iam\-authenticatorが不要になりました\! ｜ DevelopersIO](https://dev.classmethod.jp/cloud/aws/eks-update-get-token-cmd/)
- [\[超小ネタ\] Amazon Elastic Container Service for Kubernetes\(EKS\)でkubectlする際に毎回MFAを求められて面倒なのを回避する ｜ DevelopersIO](https://dev.classmethod.jp/cloud/aws/eks-mfa-skip/)
- [\[小ネタ\]ディレクトリ移動した際に自動で一時クレデンシャルを取得・設定する ｜ DevelopersIO](https://dev.classmethod.jp/cloud/aws/assumerole-with-direnv/)

## やること

- aws configureでプロファイルの設定をする
  - ~/.aws/credentials
    ```
    [default]
    aws_access_key_id = aaaaaaaaaaaaaaaaaaaa
    aws_secret_access_key = bbbbbbbbbbbbbbbbbbbbbbbbbbbb
    ```
  - ~/.aws/config
    ```
    [profile someprof]
    role_arn = arn:aws:iam::1111111111:role/xxxxx
    source_profile = default
    region = ap-northeast-1
    mfa_serial = arn:aws:iam::0000000000:mfa/yyyyy
- direnv使う
  - .envrc
    ```
    eval $(assume-role someprof)
    export KUBECONFIG="$HOME/.kube/config-someprof"
    ```