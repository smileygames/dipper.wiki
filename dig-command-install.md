ChatGPTより

以下に、代表的な各Linuxディストリビューションで`dig`コマンドをインストールする方法を示します。

### Ubuntu/Debian:
```
sudo apt update
sudo apt install dnsutils
```

### Fedora/CentOS:
```
sudo dnf install bind-utils
```

### Arch Linux:
```
sudo pacman -Syu bind-tools
```

### OpenSUSE:
```
sudo zypper install bind-utils
```

これらのコマンドを各ディストリビューションのターミナルで実行すると、`dig`コマンドがインストールされます。各ディストリビューションのパッケージマネージャーを使用して、関連するパッケージをインストールすることで`dig`コマンドを取得できます。