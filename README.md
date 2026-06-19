# Hermes Superpowers Workflow

**Полный lifecycle feature-разработки для Hermes Agent: от идеи до реализации с дизайн-документом, изолированным workspace и subagent-driven execution.**

Скил для [Hermes Agent](https://hermes-agent.nousresearch.com), реализующий 3-фазный workflow из **obra/superpowers**:

1. 🧠 **Brainstorming** — рефайнмент идеи → утверждённый дизайн-документ
2. 🌿 **Git Worktree Isolation** — изолированный workspace через git-worktree
3. 🤖 **Subagent-Driven Development** — выполнение плана через `delegate_task` с двухстадийным review

## Возможности

- 🧠 **Дизайн-документ** — структурированный spec перед написанием кода
- 🌿 **Git worktree** — изоляция изменений от основной ветки
- 🤖 **Subagent-driven** — каждая задача исполняется свежим subagent'ом с review
- ⚖️ **Двухстадийный review** — сначала spec compliance, потом code quality
- 🪟 **Windows-ready** — проверено на git-bash, fallback для проблемных команд

## Быстрый старт

### 1. Установка скила

```bash
# Из репозитория GitHub (рекомендуется)
hermes skills install https://github.com/L-MORIA/hermes-superpowers-workflow/raw/main/SKILL.md

# Или вручную — скопировать SKILL.md в папку скилов
# ~/.hermes/skills/superpowers-workflow/SKILL.md
```

### 2. Загрузка в сессию

```bash
/skill superpowers-workflow
```

### 3. Запуск

```
Задача: "Сделай систему тегов для блога"

→ Phase 1: Исследую проект, задаю вопросы, пишу spec
→ Phase 2: Создаю worktree, настраиваю проект
→ Phase 3: Dispatch subagent'ов с двухстадийным review
→ ✅ Готово: полный lifecycle с дизайном и проверкой
```

## Фазы

| Фаза | Описание | Результат |
|------|----------|-----------|
| **Phase 1: Brainstorming** | Explore → Clarify → Propose → Design → Spec → User Approval | Утверждённый дизайн-документ + план реализации |
| **Phase 2: Worktree Isolation** | Detect → Create → Setup → Verify baseline | Изолированный workspace |
| **Phase 3: Subagent-Driven** | Read plan → Dispatch → Two-stage review → Finish | Реализованная фича + review |

## Требования

- [Hermes Agent](https://hermes-agent.nousresearch.com) (установлен)
- Git (с поддержкой `git worktree`)
- Bash-совместимая оболочка (Linux, macOS, Windows git-bash)

## Структура проекта

```
hermes-superpowers-workflow/
├── SKILL.md              # Сам скил (SKILL.md)
├── README.md             # Эта инструкция
├── ARCHITECTURE.md       # Архитектура и дизайн
├── AGENTS.md             # Описание для AI-агентов
├── LICENSE               # MIT
└── .gitignore
```

## Связанные скилы

| Скил | Описание |
|------|----------|
| `plan` | Написание детальных планов реализации |
| `subagent-driven-development` | Исполнение планов через subagent'ов |
| `test-driven-development` | TDD-цикл для каждой задачи |
| `systematic-debugging` | Поиск root cause перед фиксом |
| `requesting-code-review` | Pre-commit code verification |

## Лицензия

MIT — см. [LICENSE](LICENSE)
