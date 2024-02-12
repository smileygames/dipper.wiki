ChatGPTより

以下に、代表的な各Linuxディストリビューションで`dig`コマンドをインストールする方法を示します。

### UbuntuおよびDebianベースのディストリビューション:
```
sudo apt update
sudo apt install dnsutils
```

### FedoraおよびCentOSベースのディストリビューション:
```
sudo dnf install bind-utils
```

### Arch Linuxベースのディストリビューション:
```
sudo pacman -Syu bind-tools
```

### OpenSUSEベースのディストリビューション:
```
sudo zypper install bind-utils
```

これらのコマンドを各ディストリビューションのターミナルで実行すると、`dig`コマンドがインストールされます。各ディストリビューションのパッケージマネージャーを使用して、関連するパッケージをインストールすることで`dig`コマンドを取得できます。