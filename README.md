# Pi Design — Agent Skill v0.1

Независимый skill для проектирования мобильных приложений и PWA, основанный на видеозаписи ChatGPT iOS от 2 декабря 2026 года. Инструкции на английском для переносимости между агентами; язык ответов определяется пользователем. В архиве нет исходной записи и личной переписки.

## Установка

Клонируй репозиторий так, чтобы папка `pi-design` содержала `SKILL.md`, `references/` и `assets/`.

```sh
# Codex — глобально для текущего пользователя
mkdir -p ~/.agents/skills
git clone https://github.com/peter-iglaev/pi-design.git ~/.agents/skills/pi-design

# Claude Code — глобально
mkdir -p ~/.claude/skills
git clone https://github.com/peter-iglaev/pi-design.git ~/.claude/skills/pi-design

# Hermes — профиль по умолчанию, на машине/сервере, где он работает
mkdir -p ~/.hermes/skills
git clone https://github.com/peter-iglaev/pi-design.git ~/.hermes/skills/pi-design
```

Если скилл уже установлен из этого репозитория, используй `git pull --ff-only` в его каталоге. При установке из архива скопируй папку в соответствующий каталог skills; сравни изменения перед заменой.

Для Codex на уровне репозитория можно использовать `.agents/skills/pi-design`, для Claude Code — `.claude/skills/pi-design`. Для отдельного профиля Hermes используй его каталог skills. После установки открой новую сессию, проверь обнаружение скилла и попроси агента прочитать `pi-design` перед UI-задачей. Не нужно копировать исходное видео.

## Пример вызова

`Use pi-design to redesign the Pi Pocket mobile interface. Preserve all existing functionality. Implement the app shell and module launcher first, then run visual QA and report what you tested.`

## Источники формата

- https://agentskills.io/specification
- https://developers.openai.com/codex/skills
- https://developers.openai.com/api/reference/cli
- https://code.claude.com/docs/en/skills
- https://hermes-agent.nousresearch.com/docs/user-guide/features/skills

Структура соответствует базовому Agent Skills формату; установка в реальные агенты и поведенческие evals ещё не запускались. Не является официальной дизайн-системой OpenAI и не содержит исходного кода ChatGPT. Не публикуй визуальные референсы без разрешения владельца записи.
