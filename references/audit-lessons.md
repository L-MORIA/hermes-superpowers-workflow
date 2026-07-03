# Audit Lessons: superpowers-workflow v1.0.0 → v1.1.0

Результаты самоаудита скилла (13 июня 2026). Исправлено в v1.1.0.

## Что было исправлено

| Finding | Severity | Fix |
|---------|----------|-----|
| Shell injection в `BRANCH_NAME="feat/<topic>-<date>"` | HIGH | Добавлена санитизация через `tr -dc 'a-zA-Z0-9_-'` |
| Подавление user confirmation в Phase 3 | HIGH | Смягчено: "по умолчанию не спрашивай, но если задача рискованная — сообщи" |
| Wrong worktree removal path (cd не вернулся в корень) | HIGH | Добавлен `cd "$(git rev-parse --git-common-dir)/.."` перед удалением |
| `git worktree remove` без `-f` на Windows | MEDIUM | Добавлен `-f` флаг + `rm -rf` fallback |
| `role='leaf'` в комментарии но не в вызовах | MEDIUM | `role="leaf"` добавлен во все 4 примера delegate_task |
| Stop conditions без user pause | LOW | Добавлен "пользователь запросил паузу" |
| Не было pitfall про возврат в корень | LOW | Добавлен pitfall #8 |
| Не было pitfall про Windows cleanup | LOW | Добавлен pitfall #9 |

## Ключевые уроки для работы со скиллом

1. **Всегда санитизировать user input в shell** — `tr -dc` перед подстановкой в bash-команды
2. **Отслеживать `cd`** — после `cd` куда-либо, возвращаться перед командами с относительными путями
3. **Windows ≠ Linux** — `git worktree remove` без `-f` может частично фейлиться, directory остаётся stale
4. **`role="leaf"` обязателен для delegate_task** — без него subagent может пытаться делегировать дальше (хоть leaf и default, явное указание — лучшая практика)
5. **Двухстадийный review работает** — spec review поймал gap с role='leaf', quality review подтвердил корректность фикса
