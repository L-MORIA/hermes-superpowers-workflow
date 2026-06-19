---
name: superpowers-workflow
description: "Use when starting new feature work that needs full lifecycle: design refinement → isolated workspace → subagent-driven implementation. Load this skill at the START of a new feature/project."
version: 1.1.0
author: Hermes Agent (adapted from obra/superpowers)
license: MIT
metadata:
  hermes:
    tags: [superpowers, workflow, brainstorming, git-worktree, subagent, planning]
    related_skills: [test-driven-development, systematic-debugging, requesting-code-review, plan, subagent-driven-development]
---

# Superpowers Workflow

Объединяет три методологии из **obra/superpowers** в единый последовательный workflow для Hermes Agent:

1. **Brainstorming** — рефайнмент идеи → утверждённый дизайн-документ
2. **Git Worktree Isolation** — изолированный workspace через git-worktree
3. **Subagent-Driven Development** — выполнение плана через `delegate_task` с двухстадийным review

---

## Когда использовать

- **Начало новой фичи / проекта / крупного изменения**
- Когда задача требует осмысленного дизайна перед реализацией
- Когда нужно избежать «прыгнул сразу в код без плана»
- Когда есть несколько независимых подзадач, которые можно распараллелить

**Не использовать для:**
- Однофайловых правок / багфиксов (используй `test-driven-development` или `systematic-debugging`)
- Чисто исследовательских задач (используй `spike`)
- Когда пользователь явно сказал «просто сделай, без дизайна»

---

## Workflow Overview

```
Phase 1: BRAINSTORMING
  Explore → Clarify → Propose → Design → Spec → User Approval
  
Phase 2: WORKTREE ISOLATION
  Detect isolation → Create worktree → Setup → Verify baseline
  
Phase 3: SUBAGENT-DRIVEN DEVELOPMENT
  Plan → Dispatch subagents → Two-stage review → Finish
```

**HARD GATE:** Не переходи к Фазе 2, пока Фаза 1 не завершена утверждением spec.
**HARD GATE:** Не переходи к Фазе 3, пока не создан implementation plan.

---

## Phase 1: Brainstorming (Design)

### Цель
Превратить сырую идею в утверждённый дизайн-документ, прежде чем писать код.

### Шаги

#### 1.1 Explore project context
- Посмотри файлы проекта, документацию, последние коммиты
- Используй `search_files` / `read_file` / `terminal` с git log
- Пойми текущую архитектуру и конвенции

#### 1.2 Ask clarifying questions
- Задавай вопросы **по одному за раз** (для простых задач может хватить 1 вопроса, для сложных — серия)
- Фокус: purpose, constraints, success criteria
- Предпочитай multiple-choice вопросы
- Если пользователь отвечает «да» без уточнений — считай это утверждением и продолжай

#### 1.3 Propose 2-3 approaches
- С вариантами и trade-offs
- С твоей рекомендацией и обоснованием

#### 1.4 Present design in sections
- Масштабируй секции по сложности (от пары предложений до 200-300 слов)
- После каждой секции спрашивай подтверждение
- Покрывай: архитектура, компоненты, data flow, error handling, testing

#### 1.5 Write design doc
- Сохрани в `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - Если проект не использует `docs/superpowers/`, допустимы альтернативы: `docs/design/YYYY-MM-DD-<topic>.md` или `.hermes/plans/YYYY-MM-DD-<topic>-design.md`
- Используй `write_file` для создания документа
  - **Windows note:** `write_file` не принимает `/d/...` (MSYS) как абсолютный путь — он резолвится в `C:\d\...`. Используй либо абсолютный `C:/Users/...` путь, либо создавай файл через `terminal` с `cat > path << 'EOF'`.
- Если репозиторий ещё не инициализирован — создай его: `git init && git config user.email ...`
- Закоммить: `terminal(command="git add docs/superpowers/specs/... && git commit -m 'spec: ...'")`

#### 1.6 Spec self-review
Проверь spec на:
- **Placeholder scan** — нет ли TBD/TODO/незаконченных секций
- **Internal consistency** — не противоречат ли секции друг другу
- **Scope check** — достаточно ли сфокусирован для одного impl-плана
- **Ambiguity check** — можно ли интерпретировать requirement двояко

Исправь найденное сразу (patch).

#### 1.7 User reviews spec
Покажи пользователю:
> "Spec написан и закоммичен в `<path>`. Пожалуйста, проверьте — нужны ли изменения перед тем, как я начну писать план реализации."

Жди ответа.
- Если пользователь перечислил конкретные изменения — сделай их, повторно прогони self-review, покажи снова.
- Если ответ — краткое утверждение («да», «ок», «looks good», «утверждаю», «go ahead») без конкретных замечаний — **считай это утверждением spec** и переходи к шагу 1.8. Не выпытывай изменения там, где их нет: пользователь сказал «да» — значит всё в порядке.

#### 1.8 Create implementation plan
После утверждения spec создай детальный план реализации. Используй навык `plan` или напиши план в `.hermes/plans/<topic>-plan.md`:

- Разбей на микрозадачи (2-5 минут каждая)
- Каждая задача содержит: точные пути файлов, полный код, шаги верификации
- Формат: `todo` tasks

---

## Phase 2: Git Worktree Isolation

### Цель
Обеспечить изолированный workspace, чтобы изменения не затрагивали текущую ветку.

### Шаги

#### 2.0 Detect existing isolation
```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

Проверь, не в submodule ли ты:
```bash
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**Если `GIT_DIR != GIT_COMMON` (и не submodule):** ты уже в worktree → переходи к шагу 2.4 (Setup).

**Если в submodule или `GIT_DIR == GIT_COMMON`:** нужно создать worktree.

#### 2.1 Ask user
> "Хотите, я создам изолированный worktree? Это защитит вашу текущую ветку от изменений."

Если отказались — работай в текущей директории, переходи к шагу 2.4.

#### 2.2 Create worktree
```bash
BRANCH_NAME="feat/$(echo "<topic>" | tr -dc 'a-zA-Z0-9_-')-<date>"
WORKTREE_DIR=".worktrees/$BRANCH_NAME"

# Проверь, что директория игнорируется
git check-ignore -q .worktrees || (echo ".worktrees" >> .gitignore && git add .gitignore && git commit -m "chore: ignore .worktrees")

# Создай worktree
git worktree add "$WORKTREE_DIR" -b "$BRANCH_NAME"
cd "$WORKTREE_DIR"
```

**Sandbox fallback:** если `git worktree add` падает с permission error — работай в текущей директории.

#### 2.3 Report
> "Worktree готов: `<full-path>`, ветка `<branch>`."

#### 2.4 Project Setup
Auto-detect и настрой проект:
```bash
# Node
[ -f package.json ] && npm install
# Python
[ -f requirements.txt ] && pip install -r requirements.txt
[ -f pyproject.toml ] && pip install -e .
# Rust
[ -f Cargo.toml ] && cargo build
# Go
[ -f go.mod ] && go mod download
```

#### 2.5 Verify Clean Baseline
Запусти тесты:
```bash
# Выбери подходящую команду
npm test 2>/dev/null || cargo test 2>/dev/null || python -m pytest 2>/dev/null || go test ./... 2>/dev/null
```

**Если тесты падают:** сообщи пользователю, спроси — продолжать или разбираться.
**Если тесты проходят:** сообщи готовность.

---

## Phase 3: Subagent-Driven Development

Детальная процедура выполнения плана через subagent'ов описана в скиле **`subagent-driven-development`** (загрузить: `/skill subagent-driven-development`).

### Интеграция с superpowers-workflow

| Шаг superpowers | Что делает |
|----------------|------------|
| **3.1** Read plan, create todo | Прочитай implementation plan из Фазы 1.8. Создай `todo` со всеми задачами |
| **3.2** Per-task loop → dispatch + two-stage review | Выполняется через `subagent-driven-development`: каждая задача → свежий `delegate_task` → spec review → quality review |
| **3.3** Final review | `delegate_task(goal="Final code review for entire implementation")` — проверяет все задачи целиком |
| **3.4** Finish | Удали worktree (если создавался): `cd "$(git rev-parse --git-common-dir)/.." && git worktree remove -f .worktrees/<branch>`. На Windows fallback: `rm -rf .worktrees/<branch>`. Предложи merge/PR/keep/discard |

### Важно для superpowers-workflow

- **Task'и запускать последовательно**, не параллельно — subagent'ы редактируют одни и те же файлы
- **Не останавливаться между задачами** — пауза только при BLOCKED, critical infrastructure change или по запросу пользователя
- **Worktree очищается** в основном скиле (шаг 3.4), не внутри subagent'ов
- **Финальный review** запускается из основного скила, чтобы видеть всю картину

---

## Пример полного цикла

```
User: "Сделай систему тегов для блога"

[Phase 1: Brainstorming]
→ Исследую проект, задаю вопросы
→ Предлагаю 2 подхода (embedded tags vs отдельная таблица)
→ Пишу spec в docs/superpowers/specs/2026-06-13-tags-design.md
→ User утверждает
→ Создаю план в .hermes/plans/tags-plan.md (5 задач)

[Phase 2: Worktree]
→ Создаю worktree .worktrees/feat/tags-2026-06-13
→ npm install, тесты проходят (42 passed)

[Phase 3: Subagent-driven]
→ todo: [Task 1: migration, Task 2: model, Task 3: API, ...]
→ Task 1: delegate_task → implementer → spec review → quality review ✅
→ Task 2: delegate_task → implementer → spec review → quality review ❌(хардкод) → fix → ✅
→ Task 3-5: ...
→ Final review: ✅
→ Предлагаю merge
```

---

## Common Pitfalls

1. **Пропуск Phase 1 для «простых» задач** — именно в простых задачах скрыто больше всего неявных допущений
2. **Запуск нескольких implementation subagent-ов параллельно** — они могут конфликтовать через общие файлы. Запускай последовательно
3. **Пропуск spec review перед code quality review** — неправильный порядок. Сначала compliance, потом quality
4. **Игнорирование статуса BLOCKED** — если subagent сказал, что застрял, нужно что-то менять (контекст, модель, разбивку)
5. **Создание worktree когда уже в worktree** — всегда проверяй через `GIT_DIR != GIT_COMMON`
6. **Работа в основной ветке** — никогда не начинай реализацию на main/master без явного согласия пользователя
7. **Забываю про `.gitignore` для `.worktrees/`** — без этого worktree содержимое попадёт в репозиторий
8. **Не возвращаюсь в корень репозитория перед удалением worktree** — после `cd "$WORKTREE_DIR"` относительный путь `.worktrees/<branch>` резолвится неправильно. Всегда делай `cd "$(git rev-parse --git-common-dir)/.."` перед удалением.
9. **`git worktree remove` без `-f` на Windows** — файловые блокировки могут помешать удалению. Используй `-f` и `rm -rf` fallback.

## Verification Checklist

- [ ] Фаза 1: spec написан, закоммичен, утверждён пользователем
- [ ] Фаза 1: implementation plan создан, разбит на микрозадачи
- [ ] Фаза 2: worktree создан (или пользователь отказался)
- [ ] Фаза 2: тесты проходят до начала изменений
- [ ] Фаза 3: каждая задача прошла spec review + code quality review
- [ ] Фаза 3: финальный review пройден
- [ ] Фаза 3: все тесты проходят
- [ ] Фаза 3: worktree очищен, предложены опции завершения

## Reference Files

- `references/audit-lessons.md` — уроки самоаудита скилла (выявленные и исправленные проблемы безопасности, Windows-совместимости, API usage)
