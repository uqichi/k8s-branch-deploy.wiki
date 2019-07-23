## やりたいことと目的
branchごとに衝突しないリモート確認環境を用意して、開発者の生産性・リリースの効率を向上させたい

## 先人の知恵
- [kubernetes \- Is new K8s namespace per each feature branch deployment a good practice? \- Stack Overflow](https://stackoverflow.com/questions/53158717/is-new-k8s-namespace-per-each-feature-branch-deployment-a-good-practice)
- [Dynamically Creating K8s Namespaces for Every Branch/Pull Request \- Codefresh](https://codefresh.io/kubernetes-tutorial/dynamically-creating-k8s-namespaces-every-branch-pull-request-2/)
- [Feature Deployments in Kubernetes \- ITNEXT](https://itnext.io/feature-deployments-in-kubernetes-c74bdcff0d8e)
- [Unlimited Staging Environments on Kubernetes](https://www.slideshare.net/osterman/unlimited-staging-environments-on-kubernetes)
- [Docker と Kubernetes を使って『変化に強いインフラ』を作る \| Wantedly Engineer Blog](https://www.wantedly.com/companies/wantedly/post_articles/46089)
- [Kubernetesでlatestイメージ運用する方法 \- Qiita](https://qiita.com/theoden9014/items/6e1ba5294c6d6bd37538)
- [Kubernetesのmanifest管理をkustomizeに移行した話 \- Qiita](https://qiita.com/yagince/items/1ae202f4ffad63dbc924)
- [CI/CD Pipeline を考える 〜KubeCon 2017 \+ CyberAgent の最大公倍数〜](https://www.slideshare.net/masayaaoyama14/cicd-pipeline-kubecon-2017-cyberagent)
- [GitHubへのpush時に、featureブランチ環境を自動作成する \- LCL Engineers' Blog](https://techblog.lclco.com/entry/2017/03/26/170150)
- [GKEによる無限ステージング基盤の構築 — ALL\-IN Tech Blog](http://blog.all-in.xyz/2018/08/24/k8s-unlimited-staging/)
- [Kubernetes導入で実現したい世界とその先にあるMicroservices \- Quipper Product Team Blog](https://quipper.hatenablog.com/entry/future-with-kubernetes)

## いかにブランチごとにリソースを分けるか？

### namespace?

と思いきや、以下の一文。

https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/

>It is not necessary to use multiple namespaces just to separate slightly different resources, such as different versions of the same software: use labels to distinguish resources within the same namespace.

今回のようなケースだとlabel使えと。

先人たちは結構namespace使ってるみたいだけど、本来のnamespaceの目的はアクセスコントロールのためにあるよう。

### label

というわけで。 https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/

