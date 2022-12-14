ローカル環境にAWS環境をエミュレートするため、Free版のlocal-stackというクラウドエミュレータを導入する手順。

```
仮想マシンを作成する（CentOS Steam8 minimal）
```

```
nmtui
dnf -y update
shutdown -h now
intel-vt有効化

※（任意）ここでバックアップorスナップショット取得して切り戻し可能にする
```

Python3.8のインストール

参考 https://note.com/funks_in/n/nfec7872254ec

```
dnf module -y install python39
alternatives --config python
これを選択する→ + 2           /usr/bin/python3
python --version

update-alternatives --install /usr/bin/pip pip /usr/bin/pip3.9 1
pip --version
```

```
curl https://download.docker.com/linux/centos/docker-ce.repo -o /etc/yum.repos.d/docker-ce.repo
sed -i -e "s/enabled=1/enabled=0/g" /etc/yum.repos.d/docker-ce.repo
dnf --enablerepo=docker-ce-stable -y install docker-ce
usermod -g docker user
```

docker-composeのインストール

参考 https://qiita.com/youtangai/items/ff67ceff5497a0e0b1af

```
curl -L https://github.com/docker/compose/releases/download/2.14.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

systemctl start docker
systemctl enable docker

su - user
pip install localstack
localstack start -d
localstack status services
```