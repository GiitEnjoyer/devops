# Занятие 3: пользователи, группы и права

## База

**1. Пользователи alice, bob и системный appuser**
```bash
sudo useradd -m -s /bin/bash alice
sudo useradd -m -s /bin/bash bob
sudo useradd -r -M -s /usr/sbin/nologin appuser
grep appuser /etc/passwd
```
Результат: `appuser:x:999:989::/home/appuser:/usr/sbin/nologin`
Флаги: `-r` системный (UID < 1000), `-M` без домашнего каталога, `nologin` вместо шелла.

**2. Общая папка `/srv/project`**
```bash
sudo groupadd developers
sudo usermod -aG developers alice
sudo usermod -aG developers bob
sudo mkdir /srv/project
sudo chown root:developers /srv/project
sudo chmod 770 /srv/project
```
Проверка: alice и bob создают файлы, `sudo -u appuser ls /srv/project` даёт `Permission denied`.
`-aG` с `a` обязательна, иначе дополнительные группы заменятся.

**3. Перевод прав**
- `rwxr-x---` = 750, `rw-r--r--` = 644, `rwx------` = 700
- 640 = `rw-r-----`, 755 = `rwxr-xr-x`, 600 = `rw-------`

**4. Права на SSH-ключи**
- `~/.ssh/id_ed25519` = 600: приватный ключ это удостоверение личности, его не должны читать другие пользователи машины. Бит `x` не нужен. Удаление определяется правом `w` на каталог, а не на файл.
- `~/.ssh` = 700: только владелец заходит, смотрит и меняет содержимое.
- При 644 SSH пишет `UNPROTECTED PRIVATE KEY FILE` и отказывается использовать ключ.

## Уверенно

**5. SGID и sticky на `/srv/project`**
```bash
sudo chmod 3770 /srv/project
```
`3` = `2` (SGID) + `1` (sticky), в `ls -ld`: `drwxrws--T`. Новые файлы получают группу `developers`, bob не может удалить файл alice (`Operation not permitted`). Заглавная `T`: sticky включён, но у «остальных» нет `x`. Старые файлы группу не меняют.

**6. Sudo без пароля только для nginx**
```bash
echo 'alice ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx' | sudo tee /etc/sudoers.d/alice-nginx
sudo chmod 440 /etc/sudoers.d/alice-nginx
sudo visudo -cf /etc/sudoers.d/alice-nginx
sudo -l -U alice
```
Команда указана с аргументами: разрешён только `restart nginx`. Без аргументов alice могла бы остановить любые сервисы или получить root-шелл через `systemctl status`.

**7. Файлы с SUID**
```bash
find / -xdev -perm -4000 2>/dev/null
```
`-xdev` нужен в WSL, чтобы не обходить диски Windows. Список стандартный: `su`, `sudo`, `passwd`, `mount`, `umount` и другие. Проверяют при аудите, потому что уязвимость в SUID-программе даёт повышение привилегий до root, а неожиданная запись может быть бэкдором.

## Инцидент: 403 Forbidden
Причина: файлы принадлежат root с правами 600, а nginx работает от `www-data` («остальные»). Файлам нужен `r`, каждому каталогу пути нужен `x`.
```bash
sudo chgrp -R www-data /var/www/site
sudo find /var/www/site -type d -exec chmod 750 {} \;
sudo find /var/www/site -type f -exec chmod 640 {} \;
```
Диагностика: `namei -l /var/www/site/index.html`, `tail /var/log/nginx/error.log`.

## Самопроверка
1. `2775`: первая цифра специальные биты (2 = SGID), `775` обычные права.
2. `su` переключает пользователя (пароль целевого), `sudo` выполняет команду от имени другого (свой пароль), `sudo -i` даёт login-шелл root.
3. Пароли в `/etc/shadow`; `x` в `passwd` заглушка, чтобы хэши не были доступны всем.
4. Наименьшие привилегии: давать ровно столько прав, сколько нужно. В задаче 6 разрешена одна команда.
