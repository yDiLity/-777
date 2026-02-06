# Инструкция по установке AutoLaunch

## Установленные компоненты

✅ **Rust** - версия 1.93.0  
✅ **Cargo** - версия 1.93.0  
✅ **Docker Desktop** - версия 29.2.0  
✅ **Node.js** и npm

## Требуется для полной сборки Tauri

### Windows Build Tools

Для компиляции Rust приложений на Windows необходимы инструменты сборки Visual Studio.

**Установка (требуются права администратора):**

```powershell
winget install --id Microsoft.VisualStudio.2022.BuildTools -e --override "--wait --quiet --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

**Альтернативный способ:**
1. Скачайте [Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022)
2. Запустите установщик от имени администратора
3. Выберите "Desktop development with C++"
4. Установите

После установки перезапустите терминал и выполните:
```powershell
cargo build
```

## Текущий статус

### Работает сейчас:

✅ **Веб-версия** на http://localhost:1420
- Интерфейс для ввода GitHub URL
- Реальный анализ репозиториев через GitHub API
- Определение стека технологий
- Определение команд запуска
- Парсинг зависимостей

### Реализовано в коде (требует сборки):

✅ **Rust Backend:**
- `github.rs` - парсинг GitHub URL и получение файлов через API
- `project_analyzer.rs` - анализ проектов (Node.js, Python, Rust, Go, Java, Docker)
- `commands.rs` - Tauri команды для фронтенда
- `models.rs` - модели данных

✅ **React Frontend:**
- Интеграция с Tauri API
- Fallback на мок-данные для веб-версии
- UI для управления проектами

## Запуск

### Веб-версия (работает сейчас):

```powershell
npm run dev
```

Откройте http://localhost:1420

### Tauri приложение (после установки Build Tools):

```powershell
npm run tauri dev
```

## Тестирование функционала

### Примеры репозиториев для тестирования:

1. **Node.js + React:**
   ```
   facebook/create-react-app
   ```

2. **Python + Flask:**
   ```
   pallets/flask
   ```

3. **Rust:**
   ```
   rust-lang/cargo
   ```

4. **Go:**
   ```
   golang/go
   ```

5. **Docker:**
   ```
   docker/getting-started
   ```

## Архитектура

```
-6/
├── src/                    # React фронтенд
│   ├── App.tsx            # Главный компонент
│   ├── App.css            # Стили
│   ├── main.tsx           # Точка входа
│   └── index.css          # Глобальные стили
│
├── src-tauri/             # Rust бэкенд
│   ├── src/
│   │   ├── main.rs        # Инициализация Tauri
│   │   ├── commands.rs    # API команды
│   │   ├── models.rs      # Модели данных
│   │   ├── github.rs      # Работа с GitHub API
│   │   └── project_analyzer.rs  # Анализ проектов
│   ├── Cargo.toml         # Зависимости Rust
│   └── tauri.conf.json    # Конфигурация Tauri
│
├── package.json           # Зависимости Node.js
└── vite.config.ts         # Конфигурация Vite

```

## Функциональность

### Реализовано:

1. **Анализ репозиториев:**
   - Парсинг GitHub URL (owner/repo или полный URL)
   - Получение списка файлов через GitHub API
   - Определение стека технологий
   - Определение команды запуска
   - Парсинг зависимостей

2. **Поддерживаемые технологии:**
   - Node.js (React, Vue, Next.js, Express)
   - Python (Flask, Django, FastAPI)
   - Rust (Cargo)
   - Go (Go modules)
   - Java (Maven, Gradle)
   - Docker (Dockerfile, docker-compose)
   - TypeScript
   - Статические сайты (HTML)

3. **UI:**
   - Ввод GitHub URL
   - Отображение результатов анализа
   - Управление проектами (запуск/остановка)
   - Темная/светлая тема

### В разработке:

- Реальный запуск проектов в Docker
- Мониторинг процессов
- Сканер безопасности
- Система снимков проектов
- История запусков

## Следующие шаги

1. Установить Visual Studio Build Tools (требуются права администратора)
2. Собрать Tauri приложение: `npm run tauri dev`
3. Протестировать анализ реальных репозиториев
4. Реализовать запуск проектов в Docker
