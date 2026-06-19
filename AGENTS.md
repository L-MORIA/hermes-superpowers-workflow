# AGENTS.md

## Описание для AI-агентов (Claude Code, Codex, Cursor, Copilot)

### Обзор проекта

Hermes Superpowers Workflow — скил для Hermes Agent, реализующий полный lifecycle разработки: от идеи (дизайн-документ) через изолированный workspace до subagent-driven реализации с двухстадийным review.

Методология основана на [obra/superpowers](https://github.com/obra/superpowers), адаптирована для Hermes Agent.

### Ключевые файлы

| Файл | Назначение |
|------|------------|
| `SKILL.md` | Сам скил для Hermes Agent. Устанавливается в `~/.hermes/skills/superpowers-workflow/` |
| `README.md` | Инструкция для пользователя |
| `ARCHITECTURE.md` | Архитектура и дизайн |
| `AGENTS.md` | Этот файл |

### Технологии

- **Hermes Agent** — фреймворк для запуска скила
- **Git Worktree** — изоляция изменений
- **Hermes delegate_task** — запуск subagent'ов

### Три фазы

1. **Phase 1: Brainstorming** — Explore → Clarify → Propose → Design → Spec → User Approval
   - Результат: дизайн-документ в `docs/superpowers/specs/` + план в `.hermes/plans/`
   
2. **Phase 2: Worktree Isolation** — Detect → Create → Setup → Verify baseline
   - Результат: изолированный git worktree с чистыми тестами

3. **Phase 3: Subagent-Driven Development** — Read plan → Dispatch → Two-stage review → Finish
   - Каждая задача: свежий `delegate_task` → spec review → code quality review
   - Финальный integration review всех задач
   - Очистка worktree + предложение merge/PR

### Как использовать

```python
# Загрузка скила:
/skill superpowers-workflow

# Затем дать задачу:
"Нужна фича: система тегов для блога"
# Агент выполнит Phase 1 → 2 → 3 автоматически
```

### Принципы

- **HARD GATE** между фазами: без утверждённого spec не начинать worktree, без плана не запускать subagent'ов
- **Read-only design:** Phase 1 никогда не меняет код проекта
- **Fresh subagent per task:** никакого разделения контекста между задачами
- **Two-stage review:** сначала spec compliance, потом code quality (именно в таком порядке)

### Тестирование и проверка

- Phase 2 запускает тесты проекта для verification baseline
- Phase 3 проверяет каждую задачу дважды (spec + quality)
- После Phase 3 — финальный review и проверка всех тестов

### Публикация

```bash
# Публикация в Hermes Skills Hub
hermes skills publish ./SKILL.md
```
