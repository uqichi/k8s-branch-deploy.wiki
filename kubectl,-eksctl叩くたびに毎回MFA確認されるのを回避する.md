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
    aws_access_key_id = AKIAUP5LF7M7QWFT6Y3H
    aws_secret_access_key = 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
    ```
  - ~/.aws/config
    ```
    [profile somali-dev]
role_arn = arn:aws:iam::747234762602:role/assume/somali-dev-administrator
source_profile = default
region = ap-northeast-1
mfa_serial = arn:aws:iam::309059779391:mfa/hrb-tamura-yukichi


direnv使う

`.envrc`

```
