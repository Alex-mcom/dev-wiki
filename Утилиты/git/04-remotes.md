## Модель обмена

Локальный и удалённый репозитории хранят историю независимо. Сами они не синхронизируются: обмен происходит только по команде.

- `git fetch` — получить новые объекты и обновить сведения о ветках сервера;
- `git pull` — получить и объединить с текущей веткой;
- `git push` — отправить свои коммиты на сервер.

Остальные операции (commit, log, switch, merge) выполняются локально.

### Три указателя

С веткой `main` связаны три разные ссылки.

```text
Сервер                      Локальный репозиторий

main            fetch       origin/main      снимок состояния сервера
(refs/heads)  ---------->   (refs/remotes)
                                  |
                                  |  merge или rebase
                                  v
main            push        main             собственная ветка
(refs/heads)  <----------   (refs/heads)
```

- `main` на сервере — общая ветка, меняется после чьего-либо `push`;
- `origin/main` — отслеживающая ветка (remote-tracking branch): состояние `main` на сервере на момент последнего обмена;
- `main` локальная — ветка, в которой создаются коммиты.

`origin/main` не обновляется сама. Если коллега отправил коммиты, они не видны до `git fetch`.


## git clone

Копирует существующий репозиторий и сразу настраивает связь с источником. Порядок действий при клонировании и виды клонов описаны в `01-basics.md`.

```bash
git clone git@gitlab.com:group/project.git
cd project
```

По умолчанию каталог называется по имени репозитория. Другое имя задаётся вторым аргументом: `git clone <url> my_dir`.

### Адреса репозитория

```bash
git clone git@gitlab.com:group/project.git
git clone ssh://git@gitlab.example.com:2222/group/project.git
git clone https://gitlab.com/group/project.git
git clone /srv/git/project.git
```

- первая форма — краткая запись SSH;
- вторая — полная запись SSH, нужна при нестандартном порте;
- третья — HTTPS;
- четвёртая — путь в локальной файловой системе.

### Связь с источником

Под связью понимаются настройки в `.git/config`. Это не постоянное соединение: сеть используется только при обмене (`fetch`, `pull`, `push`), сами репозитории не синхронизируются.

Связь состоит из двух уровней:

1. **Репозиторий с репозиторием (remote).** Короткое имя, за которым записан адрес. После клонирования это имя `origin`.
2. **Ветка с веткой (upstream).** Для локальной ветки указано, с какой веткой она сравнивается и откуда получает изменения.

После клонирования в `.git/config` записано:

```text
[remote "origin"]
        url = git@gitlab.com:group/project.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "main"]
        remote = origin
        merge = refs/heads/main
```

- `url` — адрес удалённого репозитория;
- `fetch` — правило (refspec): какие ветки сервера получать и под какими именами сохранять. Слева от двоеточия ветки сервера, справа их локальные копии. `*` означает любое имя, `+` разрешает обновление, даже если история ветки на сервере переписана;
- `remote` — с каким remote связана ветка `main`;
- `merge` — какая ветка на этом remote является для неё upstream.

### Участники связи

```text
Сервер (origin)         Локальный репозиторий

main      <------->     origin/main   <- - upstream - -   main
develop   <------->     origin/develop
```

- `main` на сервере — ветка в удалённом репозитории;
- `origin/main` — отслеживающая ветка (remote-tracking branch): локальная запись о том, где находилась `main` на сервере при последнем обмене. Коммиты в ней не создаются;
- `main` — локальная ветка, в которой ведётся работа.

Локальная ветка создаётся только одна — ветка сервера по умолчанию. Для остальных появляются лишь отслеживающие ветки.

### Просмотр remote: git remote -v

`git remote` выводит имена удалённых репозиториев. Ключ `-v` (verbose, подробно) добавляет адреса.

```bash
git remote -v
```

```text
origin  git@gitlab.com:group/project.git (fetch)
origin  git@gitlab.com:group/project.git (push)
```

Столбцы: имя, адрес, направление.

- `(fetch)` — адрес, откуда изменения получают (`fetch`, `pull`);
- `(push)` — адрес, куда их отправляют (`push`).

Это один remote, а не два. Адреса совпадают, пока для отправки не задан отдельный.

Команда читает только локальные настройки. Она не проверяет, доступен ли сервер и верен ли адрес.

### Просмотр веток: git branch -vv

`git branch` выводит локальные ветки. Ключ `-v` добавляет последний коммит, повторённый ключ `-vv` — ещё и upstream.

```bash
git branch -vv
```

```text
* main 1a2b3c4 [origin/main] Add Makefile
```

Части строки слева направо:

- `*` — текущая ветка;
- `main` — имя локальной ветки;
- `1a2b3c4` — сокращённый хеш последнего коммита;
- `[origin/main]` — upstream;
- `Add Makefile` — первая строка сообщения коммита.

Состояние связи указывается внутри квадратных скобок:

- `[origin/main]` — ветки указывают на один коммит;
- `[origin/main: ahead 1]` — есть один свой коммит, которого нет в upstream;
- `[origin/main: behind 2]` — в upstream есть два коммита, которых нет локально;
- `[origin/main: ahead 1, behind 2]` — ветки разошлись;
- `[origin/main: gone]` — upstream настроен, но отслеживающей ветки больше нет;
- скобок нет — upstream не настроен.

Сравнение выполняется с `origin/main`, а не с сервером напрямую. Для актуальных данных сначала нужен `git fetch`.

### Другие команды просмотра

```bash
git branch -a
git remote show origin
git status -sb
```

`git branch -a` показывает и локальные, и отслеживающие ветки (`-r` — только отслеживающие).

```text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/develop
  remotes/origin/main
```

Запись `origin/HEAD -> origin/main` означает, что веткой сервера по умолчанию считается `main`.

`git remote show origin` обращается к серверу и выводит всю связь целиком:

```text
* remote origin
  Fetch URL: git@gitlab.com:group/project.git
  Push  URL: git@gitlab.com:group/project.git
  HEAD branch: main
  Remote branches:
    develop tracked
    main    tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main (up to date)
```

`git status -sb` показывает upstream только текущей ветки:

```text
## main...origin/main [ahead 1]
```

### Виды связи веток

**Одноимённый upstream.** Обычный случай: `main` связана с `origin/main`. Без аргументов работают и `git pull`, и `git push`.

**Upstream с другим именем.** Например, `fix` связана с `origin/develop`. `git pull` получает изменения из `develop`, а `git push` без аргументов при настройке по умолчанию (`push.default=simple`) завершается отказом, так как имена различаются. Подходит, когда нужно получать изменения из общей ветки. Отправка выполняется с явным указанием:

```bash
git push -u origin fix
```

После этого upstream меняется на `origin/fix`.

**Локальный upstream.** Ветка отслеживает другую локальную ветку. В конфигурации это `remote = .`, в `git branch -vv` — `[main]` без имени remote. Сеть не используется.

**Без upstream.** `git pull` и `git push` без аргументов завершаются ошибкой (при настройках по умолчанию). Явная форма работает:

```bash
git pull origin main
git push origin draft
```

### Автоматическая настройка связи

Ветка, существующая только на сервере:

```bash
git switch develop
```

```text
branch 'develop' set up to track 'origin/develop'.
Switched to a new branch 'develop'
```

Локальной `develop` нет, но есть `origin/develop`, поэтому Git создаёт ветку и назначает upstream. Если одноимённая ветка есть на нескольких remote, нужный указывается явно.

Новая ветка от отслеживающей тоже получает upstream:

```bash
git switch -c fix origin/develop
```

Новая ветка от локальной upstream не получает:

```bash
git switch -c feature main
```

### Ручная настройка связи

Создать ветку и явно указать, отслеживать ли начальную:

```bash
git switch -c fix --track origin/develop
git switch -c draft --no-track origin/main
git switch -c experiment --track main
```

- первая команда — upstream `origin/develop`;
- вторая — ветка от `origin/main` без upstream;
- третья — локальный upstream `main`.

Назначить или заменить upstream существующей ветки:

```bash
git branch --set-upstream-to=origin/develop fix
git branch -u origin/develop
```

`-u` — краткая запись `--set-upstream-to`. Без имени ветки настраивается текущая. Отслеживающая ветка `origin/develop` должна уже существовать, иначе сначала выполняется `git fetch`.

Убрать связь:

```bash
git branch --unset-upstream fix
```

Ветки, коммиты и remote при этом не удаляются.

Назначить upstream при первой отправке новой ветки:

```bash
git push -u origin feature
```

Проверить результат:

```bash
git branch -vv
git rev-parse --abbrev-ref "feature@{upstream}"
```

Вторая команда выводит только имя upstream: `origin/feature`.

### Полезные ключи

```bash
git clone -b develop <url>
git clone -o school <url>
git clone --single-branch -b develop <url>
```

- `-b` — после клонирования перейти на указанную ветку или тег (тег даёт detached HEAD);
- `-o` — назвать remote не `origin`, а иначе;
- `--single-branch` — получать только одну ветку.

При `--depth` режим одной ветки включается автоматически. Отменяет это ключ `--no-single-branch`.

В таком клоне правило `fetch` охватывает одну ветку, и остальные не видны. Добавить ещё одну:

```bash
git remote set-branches --add origin feature
git fetch origin
git switch feature
```

### Пустой репозиторий

При клонировании пустого репозитория выводится предупреждение `You appear to have cloned an empty repository.` Это не ошибка: первый коммит создаётся и отправляется обычным способом.

## git remote

Remote — сохранённое имя для адреса удалённого репозитория. Настройки лежат в `.git/config`. Имя `origin` задаётся по умолчанию при клонировании и не имеет особых свойств.

### Просмотр

```bash
git remote
git remote -v
git remote show origin
```

- без аргументов — только имена;
- `-v` — адреса для fetch и push;
- `show` — адреса, ветки сервера и настройки отслеживания; обращается к серверу.

### Добавление

Пример: репозиторий создан через `git init`, на сервере подготовлен пустой проект.

```bash
git remote add origin git@gitlab.com:user/project.git
git push -u origin main
```

`git remote add` только записывает настройку и не обращается к серверу. Ошибка в адресе обнаружится при первом обмене.

Если на сервере уже есть коммиты, не связанные с локальной историей (например, README, созданный платформой), `push` будет отклонён. Проще клонировать такой репозиторий и перенести файлы в него.

### Изменение

```bash
git remote set-url origin git@gitlab.com:user/project.git
git remote set-url --push origin git@gitlab.com:user/mirror.git
git remote rename origin school
git remote remove school
```

- `set-url` — заменить адрес, например при переходе с HTTPS на SSH;
- `set-url --push` — задать отдельный адрес только для отправки;
- `rename` — переименовать вместе с отслеживающими ветками и настройками;
- `remove` — удалить remote и его отслеживающие ветки. Локальные ветки и репозиторий на сервере не затрагиваются.

## SSH

SSH — протокол защищённого доступа. Вместо пароля используется пара ключей:

- закрытый ключ хранится на компьютере и никому не передаётся;
- открытый ключ (файл `.pub`) добавляется на сервер.

HTTPS вместо ключей использует имя пользователя и токен доступа.

### Создание ключа

Сначала следует проверить, нет ли уже готового:

```bash
ls ~/.ssh
```

Если пары `id_ed25519` и `id_ed25519.pub` нет, она создаётся:

```bash
ssh-keygen -t ed25519 -C "ivan@example.com"
```

Команда спрашивает путь к файлу и парольную фразу. Фраза защищает закрытый ключ, если файл попадёт к постороннему. При существующем файле предлагается перезапись, соглашаться на неё не следует: старый ключ будет потерян.

### ssh-agent

Агент хранит расшифрованный ключ в памяти, чтобы не вводить фразу при каждом обмене.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Первая команда запускает агент, вторая добавляет ключ, третья показывает добавленные. Во многих графических системах агент уже запущен.

### Добавление ключа в GitLab

```bash
cat ~/.ssh/id_ed25519.pub
```

Строку целиком нужно скопировать в настройки профиля GitLab, раздел SSH Keys.

### Проверка

```bash
ssh -T git@gitlab.com
```

При первом подключении SSH показывает отпечаток ключа сервера и просит подтверждения. Отпечаток следует сверить с опубликованным администратором или документацией платформы. После подтверждения ключ сервера записывается в `~/.ssh/known_hosts`.

Успешный ответ GitLab:

```text
Welcome to GitLab, @user!
```

### ~/.ssh/config

Задаёт параметры подключения для конкретного сервера: порт, пользователя, файл ключа.

```text
Host gitlab.example.com
    User git
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_school
    IdentitiesOnly yes
```

После этого порт в адресе указывать не нужно:

```bash
git clone git@gitlab.example.com:group/project.git
```

### Типичные ошибки

- `Permission denied (publickey)` — сервер не принял ни один ключ: открытый ключ не добавлен или используется не тот файл.
- `UNPROTECTED PRIVATE KEY FILE` — закрытый ключ доступен другим пользователям.
- `REMOTE HOST IDENTIFICATION HAS CHANGED` — ключ сервера отличается от сохранённого. Причиной может быть переустановка сервера или перехват соединения, поэтому до выяснения причины запись удалять не следует.

Права на файлы:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
```

Подробный журнал подключения, где видно, какие ключи предлагаются:

```bash
ssh -vT git@gitlab.com
```

## Отслеживающие ветки

Для локальной ветки можно назначить upstream — ветку, с которой она сравнивается и обменивается по умолчанию. Тогда `git pull` и `git push` работают без аргументов.

Два похожих понятия:

- `origin/main` — отслеживающая ветка, локальная копия сведений о сервере;
- upstream ветки `main` — настройка, указывающая, что `main` связана с `origin/main`.

### Просмотр связей

```bash
git branch -vv
git rev-parse --abbrev-ref "@{u}"
```

```text
  develop 5d6e7f8 [origin/develop: behind 2] Add tests
* main    1a2b3c4 [origin/main: ahead 1] Fix parser
  draft   9a8b7c6 Try new format
```

- `ahead 1` — в локальной ветке есть один коммит, которого нет в upstream;
- `behind 2` — в upstream есть два коммита, которых нет локально;
- `ahead 1, behind 2` — ветки разошлись;
- без квадратных скобок — upstream не настроен;
- `gone` — upstream настроен, но отслеживающей ветки больше нет.

`@{u}` — сокращённая запись upstream текущей ветки. Числа считаются по данным последнего обмена, поэтому перед проверкой выполняют `git fetch`.

### Настройка

```bash
git switch develop
git switch -c fix --track origin/develop
git branch -u origin/main
git branch --unset-upstream
git push -u origin feature
```

- `git switch develop` — если локальной ветки нет, а `develop` есть ровно на одном remote, создаётся локальная ветка с настроенным upstream;
- `--track` — создать ветку с другим именем, отслеживающую указанную;
- `-u` у `git branch` — назначить upstream текущей ветке;
- `--unset-upstream` — убрать связь;
- `-u` у `git push` — отправить ветку и назначить upstream.

Коммитить прямо в `origin/main` нельзя: переход на неё возможен только в detached HEAD.

## git fetch

Получает с сервера отсутствующие объекты и обновляет отслеживающие ветки. Локальные ветки, индекс и рабочий каталог не меняются, поэтому команда безопасна в любой момент.

```bash
git fetch
git fetch origin
git fetch origin main
git fetch --all
git fetch --prune
```

- без аргументов — с remote из upstream текущей ветки, иначе с `origin`;
- `origin` — все ветки указанного remote;
- `origin main` — только одна ветка;
- `--all` — все remote;
- `--prune` — удалить отслеживающие ветки, которых на сервере больше нет.

Очистку можно включить постоянно:

```bash
git config --global fetch.prune true
```

### Просмотр полученного

```bash
git fetch
git log --oneline main..origin/main
git log --oneline origin/main..main
git diff main...origin/main
```

- первая `log` — входящие коммиты;
- вторая — свои коммиты, ещё не отправленные;
- `diff` с тремя точками — изменения на сервере после расхождения.

Чтобы посмотреть или собрать версию сервера без изменения своих веток:

```bash
git switch --detach origin/main
make
git switch -
```

## git pull

Выполняет `git fetch`, затем объединяет upstream с текущей веткой. Остальные локальные ветки не обновляются.

```bash
git pull
git pull origin main
```

Вторая форма получает `main` с сервера и объединяет с той веткой, на которой находится разработчик, как бы она ни называлась.

### Способ объединения

Если локальных коммитов нет, выполняется fast-forward. Если ветки разошлись, а способ не задан ни ключом, ни настройкой, современные версии Git останавливаются:

```text
fatal: Need to specify how to reconcile divergent branches.
```

Выбор делается ключом:

```bash
git pull --ff-only
git pull --no-rebase
git pull --rebase
```

- `--ff-only` — только fast-forward, при расхождении ошибка без изменения ветки;
- `--no-rebase` — слияние, при расхождении появляется коммит слияния;
- `--rebase` — перенести свои коммиты поверх серверных.

```text
исходное:          A---B---C   origin/main
                        \
                         D     main

--no-rebase:       A---B---C
                        \   \
                         D---M   main

--rebase:          A---B---C---D'   main
```

### Настройка по умолчанию

Задаётся один из вариантов:

```bash
git config --global pull.ff only
git config --global pull.rebase true
git config --global pull.rebase false
```

Вариант `pull.ff only` самый осторожный: Git не объединяет разошедшиеся ветки без явного решения.

### Незафиксированные изменения и конфликты

```bash
git pull --rebase --autostash
```

`--autostash` временно убирает незафиксированные правки и возвращает их после обновления.

Конфликты разрешаются так же, как описано в `03-branches.md`. Завершение зависит от способа:

- после слияния — `git merge --continue` или `git merge --abort`;
- после rebase — `git rebase --continue` или `git rebase --abort`.

При `--rebase` стороны `ours` и `theirs` выглядят обратными по тем же причинам, что и при обычном rebase.

## git push

Отправляет коммиты и перемещает ветку на сервере. Незафиксированные изменения не отправляются.

### Формы записи

```bash
git push
git push origin main
git push -u origin feature
git push -u origin HEAD
git push origin local-name:remote-name
```

- без аргументов — отправить текущую ветку в её upstream;
- `origin main` — отправить ветку `main`;
- `-u` — дополнительно назначить upstream;
- `HEAD` — ветка с тем же именем, что у текущей;
- через двоеточие — слева локальная ветка, справа имя на сервере.

По умолчанию действует режим `push.default=simple`: `git push` без аргументов отправляет текущую ветку только в upstream с тем же именем.

### Новая ветка

```bash
git switch -c feature
git push
```

```text
fatal: The current branch feature has no upstream branch.
```

Первую отправку выполняют с `-u`:

```bash
git push -u origin feature
```

Начиная с Git 2.37 upstream можно назначать автоматически:

```bash
git config --global push.autoSetupRemote true
```

### Отклонённая отправка

Если на сервере есть коммиты, которых нет локально, отправка отклоняется.

```text
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '...'
```

Пометка `(fetch first)` означает, что серверные коммиты ещё не получены, `(non-fast-forward)` — что локальная ветка не содержит известных коммитов сервера.

Порядок действий:

```bash
git fetch
git log --oneline --graph main origin/main
git pull --rebase
make && make test
git push
```

Принудительная отправка здесь не нужна: она удалила бы чужие коммиты из ветки.

Отказ с пометкой `remote rejected` означает запрет на стороне сервера, например защищённую ветку. Причина указывается в сообщении.

### Теги

Обычный `git push` теги не отправляет. Работа с тегами описана в `06-workflow.md`.

## Принудительная отправка

Нужна, когда история ветки переписана (`rebase`, `commit --amend`) и старая вершина на сервере уже не является предком новой. Ветка на сервере заменяется локальной.

### --force

```bash
git push --force origin feature
```

Заменяет ветку без проверки. Коммиты, отправленные другими после последнего обмена, перестают быть частью ветки.

### --force-with-lease

```bash
git push --force-with-lease origin feature
```

Заменяет ветку, только если на сервере она находится там же, где локальная `origin/feature`. Если кто-то отправил новые коммиты, выводится отказ `(stale info)`.

Проверка опирается на отслеживающую ветку. Если выполнить `git fetch` (или это сделала в фоне среда разработки) и не посмотреть на полученное, защита перестаёт работать.

### --force-if-includes

```bash
git push --force-with-lease --force-if-includes origin feature
```

Дополнительно проверяет, что полученные коммиты были учтены в локальной ветке перед переписыванием. Доступен с Git 2.30 и применяется вместе с `--force-with-lease`.

### Правила

- не переписывать общие ветки (`main`, `develop`);
- указывать remote и ветку явно;
- перед отправкой выполнить `git fetch` и проверить, нет ли чужих коммитов;
- по умолчанию использовать `--force-with-lease`.

## Ветки на сервере

### Удаление

```bash
git push origin --delete feature
```

Локальная ветка остаётся, она удаляется отдельно:

```bash
git branch -d feature
```

Ветку по умолчанию и защищённые ветки сервер удалить не позволит.

### Переименование

Отдельной команды нет: отправляется ветка с новым именем, старая удаляется.

```bash
git branch -m old-name new-name
git push -u origin new-name
git push origin --delete old-name
```

Перед этим нужно убедиться, что со старой веткой никто не работает и к ней не привязан открытый merge request.

### Устаревшие ссылки

Если ветку удалил кто-то другой, отслеживающая ветка остаётся локально до очистки.

```bash
git fetch --prune
git branch -vv
```

Локальные ветки с пометкой `gone` проверяют и удаляют вручную.

## Сквозной сценарий

Задача: добавить в `s21_grep` флаг `-v`. Права на отправку веток в репозиторий есть, объединение с `main` выполняется на сервере через merge request.

### 1. Получение репозитория

```bash
git clone git@gitlab.com:group/s21_grep.git
cd s21_grep
```

Если репозиторий уже склонирован, нужно обновить основную ветку:

```bash
git switch main
git pull --ff-only
```

### 2. Ветка задачи

```bash
git switch -c feature/flag-v
```

### 3. Изменения и коммит

```bash
vim grep.c
make && make test
git status
git diff
git add grep.c
git diff --staged
git commit -m "Add -v flag"
```

### 4. Первая отправка

```bash
git push -u origin feature/flag-v
```

### 5. Обновление относительно main

Пока шла работа, в `main` появились новые коммиты.

```bash
git fetch
git log --oneline HEAD..origin/main
git rebase origin/main
make && make test
```

При конфликте: исправить файл, выполнить `git add`, затем `git rebase --continue`.

### 6. Повторная отправка

После rebase коммиты ветки стали новыми, поэтому обычный `push` будет отклонён. Ветка используется одним человеком, значит допустима принудительная отправка с проверкой.

```bash
git push --force-with-lease --force-if-includes
```

### 7. Объединение

В GitLab создаётся merge request из `feature/flag-v` в `main`. Порядок его оформления относится к `06-workflow.md`.

### 8. Завершение

После объединения:

```bash
git switch main
git pull --ff-only
git fetch --prune
git branch -d feature/flag-v
```

Если сервер не удалил ветку при объединении:

```bash
git push origin --delete feature/flag-v
```

При объединении со squash или rebase на сервере коммиты в `main` получают другие хеши, и `git branch -d` сообщит, что ветка не слита. Убедившись, что изменения есть в `main`, ветку удаляют через `-D`.

## Источники

- [Pro Git: удалённые репозитории](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- [Pro Git: удалённые ветки](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
- [git-clone](https://git-scm.com/docs/git-clone)
- [git-remote](https://git-scm.com/docs/git-remote)
- [git-fetch](https://git-scm.com/docs/git-fetch)
- [git-pull](https://git-scm.com/docs/git-pull)
- [git-push](https://git-scm.com/docs/git-push)
- [GitLab: SSH-ключи](https://docs.gitlab.com/user/ssh/)