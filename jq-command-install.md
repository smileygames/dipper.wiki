`jq`コマンドは、JSONデータの解析や操作を行うための便利なツールです。`jq`は一般的にLinuxやmacOSなどのUnix系オペレーティングシステムで利用されます。

`jq`をインストールする方法は、お使いのオペレーティングシステムによって異なります。

### Ubuntu / Debian:

UbuntuやDebianなどのディストリビューションでは、`apt`を使って`jq`をインストールできます。

```bash
sudo apt update
sudo apt install jq
```

### CentOS / RHEL:

CentOSやRHELなどのディストリビューションでは、`yum`を使って`jq`をインストールできます。

```bash
sudo yum install epel-release   # epelリポジトリを追加（必要な場合）
sudo yum install jq
```

### macOS:

macOSでは、Homebrewを使って`jq`をインストールできます。

1. Homebrewをインストールしていない場合は、[Homebrewの公式サイト](https://brew.sh/index_ja)からインストールします。

2. インストールが完了したら、次のコマンドで`jq`をインストールします。

```bash
brew install jq
```

これで`jq`がインストールされ、利用できるようになります。

他のUnix系オペレーティングシステムにおいても、各ディストリビューションのパッケージマネージャを使って`jq`をインストールできる場合があります。また、ソースコードから`jq`をビルドしてインストールすることも可能ですが、一般的にはパッケージマネージャを利用する方法が簡単で推奨されます。