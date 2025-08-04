
# neo-design-patterns-hw-04

## Породжувальні патерни

1. **Singleton (Одинак)** — глобальний AppConfigService
2. **Builder (Будівельник)** — створення документу з частин
3. **Prototype (Прототип)** — клонування профілю користувача

## Структура
```
/src
  /singleton
    AppConfigService.ts
    main.ts
  /builder
    DocumentBuilder.ts
    main.ts
  /prototype
    UserProfilePrototype.ts
    UserProfile.ts
    main.ts
```

## Запуск
```bash
npx ts-node src/singleton/main.ts
npx ts-node src/builder/main.ts
npx ts-node src/prototype/main.ts
```
