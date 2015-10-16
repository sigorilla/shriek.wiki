# SSH Key for server (on local machine)
1. `ssh-keygen -t rsa`
  * Можно изменить имя файла, но лучше этого не делать. Default: `id_rsa`
  * passphrase не пишите, оставьте пустым
1. `cat ~/.ssh/id_rsa.pub | ssh shriek@128.199.39.245 'cat >> ~/.ssh/authorized_keys'`

Если все сделано правильно, то выполните:

```bash
ssh shriek@128.199.39.245 "ssh -T git@github.com"
```

Вы должны увидеть такое сообщение:

> Hi `sigorilla`! You've successfully authenticated, but GitHub does not provide shell access.

# PM2

Для удаленного обновления используем NPM пакет `pm2`

1. `npm install -g pm2@latest`
1. `pm2 deploy <environment_key>`, где `environment_key` - либо `dev` (тестирование, разработка), либо `production` (`master` ветка)
