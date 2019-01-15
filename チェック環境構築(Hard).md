# はじめに
個人的に使っているチェック環境を共有します。

普通にサーバを通さずにローカルでページのチェックをした場合、headerやfooterが表示されないので、

ここでは仮想環境を構築して、そこにサーバを立てることにより、ウンタラカンタラ

全て無料です

過去に何度か試しましたが、windowsはよくわからん(ググったら結構記事あるから一応できるっぽい)

細かい説明は省きます

# 手順
## 1.仮想環境の準備
　[vagrant](https://www.vagrantup.com/)をダウンロード

　[VirtualBox](https://www.virtualbox.org/)をダウンロード
## 2.仮想環境の構築
  terminalで
 `vagrant box add centos7 https://github.com/tommy-muehle/puppet-vagrant-boxes    /releases/download/1.1.0/centos-7.0-x86_64.box`