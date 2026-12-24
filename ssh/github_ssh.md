# Настройка на SSH автентикация за GitHub

Това ръководство описва стъпките за еднократна настройка на SSH ключ в Linux, така че да не се налага да въвеждаш пароли или токени (PAT) при всяко `push`/`pull` действие към GitHub.

---

## 1. Генериране на нов SSH ключ

Най-добрият и модерен алгоритъм за GitHub е `ed25519`.

```bash
ssh-keygen -t ed25519 -C "tvoiat_email@example.com"
```

* **Важно при въпроса за име на файла:**  
  `Enter file in which to save the key (/home/<user>/.ssh/id_ed25519):`  
  * Ако оставиш полето празно (натиснеш **Enter**), ключът ще се запише директно в `~/.ssh/id_ed25519`.
  * Ако искаш отделно име (например `github`), **напиши пълния път**, иначе файловете ще се създадат в текущата ти директория:
    ```text
    /home/<user>/.ssh/github
    ```
* **Passphrase:** Можеш да зададеш парола за допълнителна сигурност или да я оставиш празна (двукратно натискане на **Enter**).

*(Ако вече си ги създал в `~/`, премести ги и оправи правата им:)*
```bash
mv ~/github ~/github.pub ~/.ssh/
chmod 600 ~/.ssh/github
chmod 644 ~/.ssh/github.pub
```

---

## 2. Копиране и добавяне на публичния ключ в GitHub

Изведи съдържанието на **публичния** ключ (файла, завършващ на `.pub`):

```bash
cat ~/.ssh/github.pub
```

> **Внимание:** Никога не споделяй и не качвай в GitHub частния ключ (файла **без** разширение `.pub`).

1. Влез в GitHub → **Settings** → **SSH and GPG keys**.
2. Натисни **New SSH key**.
3. В **Title** напиши описателно име (например `HP EliteBook Linux`).
4. В **Key type** остави `Authentication Key`.
5. В **Key** постави целия ред от командата `cat` (започва с `ssh-ed25519`).
6. Натисни **Add SSH key**.

---

## 3. Конфигуриране на `~/.ssh/config`

Ако ключът ти не се казва стандартно `id_ed25519`, кажи на SSH да го използва автоматично за GitHub. Създай или редактирай файла `~/.ssh/config`:

```bash
nano ~/.ssh/config
```

Добави следния блок (замени `github` с името на твоя файл, ако е различно):

```text
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/github
  IdentitiesOnly yes
```

Запази файла и задай правилни права:

```bash
chmod 600 ~/.ssh/config
```

---

## 4. Тестване на връзката

Изпълни в терминала:

```bash
ssh -T git@github.com
```

* Първия път ще те попита дали се доверяваш на отпечатъка на сървъра (`Are you sure you want to continue connecting?`) — напиши `yes` и натисни **Enter**.
* Успешният резултат изглежда така:
  ```text
  Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
  ```
  *(Съобщението „does not provide shell access“ е нормално — GitHub разрешава SSH само за Git операции, не и за интерактивен терминал.)*

---

## 5. Работа с хранилища (Clone и превключване от HTTPS към SSH)

### Клониране на ново хранилище през SSH
Вместо `https://...`, използвай SSH адреса (от бутона **Code → SSH** в GitHub):

```bash
git clone git@github.com:<username>/<repo-name>.git
```

### Превключване на съществуващо хранилище от HTTPS към SSH
Ако при `git push` все още ти иска парола или токен (`Password for 'https://...'`), значи локалното репо ползва HTTPS.

1. Провери текущия адрес:
   ```bash
   git remote -v
   ```
2. Превключи го към SSH:
   ```bash
   git remote set-url origin git@github.com:<username>/<repo-name>.git
   ```
3. Пробвай отново:
   ```bash
   git push
   ```
   Вече трябва да качва промените без да иска парола или токен.

---

## Бързи съвети при проблеми

* **Проверка на правата на папката `.ssh`:**
  ```bash
  chmod 700 ~/.ssh
  ```
* **Добавяне на ключа към `ssh-agent` (ако си сложил passphrase и не искаш да я пишеш постоянно):**
  ```bash
  eval "$(ssh-agent -s)"
  ssh-add ~/.ssh/github
  ```
* **Изтекъл или изтекъл публично токен (PAT):** Ако някога си използвал HTTPS с вграден в URL-а токен (`ghp_...`) и той е станал публичен, изтрий го от GitHub → **Settings → Developer settings → Personal access tokens**.