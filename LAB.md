# LAB — день 4

Курс: [«Интенсив по погружению в GIT»](https://slurm.io/git-intensive)


## Базовая задача — `01-merge-vs-rebase`

### Стартовое состояние

Был создан локальный репозиторий и Initial commit. Затем в Github был создан пустой удаленный репозиторий, к которому был привязан локальный репозиторий.

Далее создана ветка feat/perf-tuning и выполнены правки в 4 файлах:
- webapp/config.py
- webapp/services.py
- webapp/templates/index.html
- Dockerfile

Затем в ветке main были выполнены правки в тех же файлах, но уже другого содержания. Сделано это было в целях создания имитации изменений в файлах, которые спровоцируют конфликт при слиянии веток.

```bash
# git log --oneline --graph --all
```

![Шаги до конфликта](screenshots/01-pre-merge-history.png)

### Путь A — через `merge`

Была создана ветка `experiment/merge` от ветки `main` и запущен merge c `feat/perf-tuning`:

```bash
git switch main
git switch -c experiment/merge
git merge feat/perf-tuning
```
В последствии чего возник конфликт, который разрешался через VS Code Merge Editor:
![Состояние Merge Editor / CLI на момент конфликта](screenshots/02-merge-conflict.png)

Результат выполнения финального merge-коммита:
![Финальный merge-коммит](screenshots/03-merge-result.png)

### Путь B — через `rebase`
Была создана ветка `experiment/rebase` от `feat/perf-tuning` и выполнен rebase
Конфликты разрешалиcь через VS Code Merge Editor.

```bash
git switch feat/perf-tuning
git switch -c experiment/rebase
git rebase main
```


![История после rebase](screenshots/04-rebase-result.png)

### Сравнение

Финальная история всех веток рядом:

![Сравнение историй experiment/merge vs experiment/rebase](screenshots/05-history-comparison.png)

При merge происходит вливание чужой ветки в свою, а при rebase переносятся свои коммиты поверх чужой ветки, поэтому стороны конфликта меняются местами.

В процессе сравнения было замечено, что размер истории отличается, т.к rebase выполняется без дополнительного коммита, соответственно повышается читаемость лога, были изменены хеши переносимых коммитов, при `merge` остается ветка в истории, при `rebase` отдельной ветки изменений не остается.

### Какой подход я бы выбрал(а) в команде и почему

Для слияния готовой фичи в общий `main` через PR — `merge` (или `merge --no-ff`); для обновления **своей** приватной ветки от свежего `main` перед PR — `rebase`. 
Но rebase в публичных ветка использовать нельзя, т.к  через rebase переписывается история и у других пользователей репозитория могут возникнуть расхождения истории, дублирование коммитов и конфликты.

## Задания со звездочкой

### ⭐1 — `git pull` vs `git pull --rebase`

Был создан коммит локально, затем создан коммит в удаленном репозитории, в итоге истории разошлись.

Первым  вариантом решения было использование `merge` через `git pull --no-rebase origin main`.
Git объединил две истории и создал merge-коммит.

Затем выполнен откат этого merge-коммита и для решения был использован  `rebase`, тем самым история коммитов стала меньше и приняла вид единой ветки.

![Состояние истории до/после pull --rebase](screenshots/star-1-pull-rebase.png)


Также для удобства был добавлен в `~/.gitconfig` параметр, определяющий использование `rebase` по умолчанию:
```bash
git config --global pull.rebase true
```

