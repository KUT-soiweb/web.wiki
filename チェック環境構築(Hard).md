# はじめに
個人的に使っているチェック環境を共有します。

普通にサーバを通さずにローカルでページのチェックをした場合、headerやfooterが表示されません。(ssiを使っているため)

そこで仮想環境を構築し、そこにサーバを立てることにより、ウンタラカンタラ

全て無料です

過去に何度か試しましたが、windowsはよくわからん(ググったら結構記事あるから一応できるっぽい)

細かい説明は省きます

それぞれの手順でエラーが出たら、都度エラーをコピペしてググってください

# 手順
## 1.仮想環境の準備
 * [vagrant](https://www.vagrantup.com/)をダウンロード

 * [VirtualBox](https://www.virtualbox.org/)をダウンロード

 * terminalで
 `$ vagrant box add centos7 https://github.com/tommy-muehle/puppet-vagrant-boxes    /releases/download/1.1.0/centos-7.0-x86_64.box`

## 2.仮想環境の構築
 1.でVirtualBoxをダウンロードしたときに、ホームディレクトリあたりに「VirtualBox」というディレクトリができてる、多分

 `$ mkdir VirtualBox/check(<-任意のディレクトリ名、ここではcheckに)`
 
 `$ cd VirtualBox/check`

 `$ vagrant init centos7`

 このとき「Vagrantfile」というファイルができていることを`$ ls`などで確認

## 3.仮想環境の起動
 `$ cd VirtualBox/check`

 `$ vagrant up`仮想マシン起動

 `$ vagrant ssh`ログイン

### 補足
 `$ vagrant halt`仮想マシン停止

 `$ vagrant reload`仮想マシン再起動

 `$ vagrant destroy`仮想マシン削除

 `$ exit`仮想マシンからログアウト

## 4.ネットワーク設定
### vagrantの設定
 仮想マシンが起動することを確認したら、一度`$ exit`でログアウトし、

 Vagrantfileの３５行目くらい？のipアドレスについての記述のコメントを外し有効にする

 `# config.vm.network "private_network", ip: "192.168.33.10"`

　　↓

 `  config.vm.network "private_network", ip: "192.168.33.10"`

 `$ vagrant reload`

 `$ vagrant ssh`

 `$ sudo su`  管理者ログイン -> `# exit`でログアウト

 `# yum install -y httpd`

### 本体の設定(大学wifiで作業する場合のみ)(もしかしたら研究室？)
「システム環境設定」->「ネットワーク」->「詳細」->「プロキシ」->「プロキシ設定を使用しないホストとドメイン」に192.168.33.10を追加

画像


## 5.test
 `# cd /var/www/html`

 `# vim index.html` -> ファイル名はindex.htmlで、vimじゃなくてもとりあえず新規作成+中身かけたらok

 `systemctl start httpd`

 `systemctl stop firewalld`

 ブラウザのシークレットモードで「192.168.33.10」にアクセス（ページが更新されていないなどが多々あるためシークレットモードが良いかと）

### error
 「このサイトにアクセスできません」 -> apacheが起動できていない

 「Testing 123...」 -> apacheは正常に起動しているが、表示するページがない

 「I-FILTER ページを表示できません」 -> 本体のネットワーク設定(大学内のみ) (諸説あり)

--------------チュートリアル終了(他の環境を構築する際もこの辺)

## 6.gitの準備
 `$ sudo su`

 `# yum install -y git`

 `# cd /var/www/html`

 `# git clone https://[githubのユーザ名]@github.com/KUT-soiweb/web.git`

Document root
119行目
DocumentRoot "/var/www/html"
DocumentRoot "/var/www/html/web"


`LoadModule include_module modules/mod_include.so

  <Directory /var/www/html/web>

    Options Includes Indexes FollowSymLinks

  </Directory>`

`# systemctl restart httpd` 

## 7.ファイル作成やチェック
 `# git pull`や`# git checkout`などチェックなどに必要な下準備は同じなので割愛

 `# systemctl start httpd`と`# systemctl stop firewalld`が実行されていることを確認

 shtmlファイルはApacthは初期状態では認識してくれないのでipアドレスの後にファイル名を指定する必要がある

  例:192.168.33.10/oc_2018/index.shtml

## 終
 「やったー！ヘッダーやフッターが表示されてる！」
