
## IPアドレス制限

指定のIPアドレスからしか接続できないように設定する。

`/etc/hosts.allow` で許可するものを設定。

```
ALL: 127.0.0.1
sshd: 192.168.xxx.xxx
```

`/etc/hosts.deny` ですべて拒否する。

```
ALL:ALL
```

## パスワード認証を無効化

`/etc/ssh/sshd_config` に以下を設定する。

```
PasswordAuthentication no
```

`~/.ssh/authorized_keys` に公開鍵を設定する。

```
ssh-ed25519 XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## ルートのログインを無効化

同じく `/etc/ssh/sshd_config` に以下を設定する。

```
PermitRootLogin no
```

※sshd_config の反映には再起動コマンドを実行する

```
# systemctl restart sshd
```