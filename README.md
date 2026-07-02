# Software3DViewer — сборка и установка

Простой 3D-вьювер на Java/JavaFX, упакованный в автономный установщик для Windows,
не требующий предустановленной Java на машине пользователя.

Репозиторий: https://github.com/D4nfor/Software3DViewer

## Состав решения

1. **Java/JavaFX-приложение** (`com.cgvsu.Main`) — сам 3D-вьювер.
2. **jpackage** — упаковывает jar-файл вместе со встроенной JRE в автономный
   `app-image` (папка с exe и рантаймом), не требующий Java на целевой машине.
3. **Python-установщик с GUI** (`install_gui.py` / `uninstall_gui.py`) — копирует
   app-image в `Program Files`, создаёт ярлыки и регистрирует приложение в
   разделе "Программы и компоненты" через `winreg`.

## Требования для сборки

- JDK 17+ с `jpackage` в комплекте (тестировалось на Eclipse Adoptium JDK 25)
- Maven
- WiX Toolset v3 (для `jpackage --type exe`, если нужен MSI/EXE-инсталлятор от jpackage;
  для варианта с Python-установщиком не обязателен)
- Python 3.12+ с пакетами `pywin32`, `pyinstaller`

Сборка выполняется **на Windows** — JavaFX-зависимости публикуются с
классификатором ОС (`win`/`linux`/`mac`), и нативные библиотеки должны
соответствовать целевой платформе.

## Сборка приложения

```powershell
cd Software3DViewer
mvn clean compile assembly:single -DskipTests=true
```

Результат: `target/cgvsu.jar` (fat-jar со всеми зависимостями).

> **Важно:** main-класс в манифесте указывает не на `com.cgvsu.Main`
> (класс, наследующий `javafx.application.Application`), а на отдельный
> `com.cgvsu.Launcher`, который просто вызывает `Main.main(args)`.
> Без этого `java -jar` отказывается запускать приложение с ошибкой
> `JavaFX runtime components are missing` — известное ограничение JavaFX
> при запуске через classpath-манифест.

## Упаковка в app-image

```powershell
jpackage --type app-image --input target --name Software3DViewer ^
  --main-jar cgvsu.jar --main-class com.cgvsu.Launcher --dest dist
```

Результат: `dist/Software3DViewer/` — папка со встроенной JRE и exe-файлом,
запускается без установки Java.

## Сборка установщика

1. Подготовь рабочую папку, например `installer_build/`, положи туда
   `install_gui.py` и `uninstall_gui.py`.
2. Установи зависимости:
   ```powershell
   pip install pywin32 pyinstaller
   ```
3. Собери исполняемые файлы:
   ```powershell
   pyinstaller --onefile --uac-admin --windowed --name uninstall uninstall_gui.py
   pyinstaller --onefile --uac-admin --windowed --name install install_gui.py
   ```
   Флаг `--uac-admin` встраивает манифест, требующий прав администратора
   (нужны для записи в `Program Files` и `HKEY_LOCAL_MACHINE`).
4. Собери финальный дистрибутив в отдельной папке (например `release/`):
   ```
   release/
   ├── install.exe
   ├── uninstall.exe
   └── app/              ← содержимое dist/Software3DViewer (см. выше)
   ```

## Установка / удаление

- Запусти `install.exe` от имени администратора (UAC-запрос появится
  автоматически) → выбери папку установки и нужные ярлыки → "Установить".
- Приложение появится в **Параметры → Приложения → Установленные приложения**,
  удаление доступно оттуда же (запускает `uninstall.exe`).

## Что регистрируется в реестре

Установщик создаёт ключ:
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Software3DViewer
```
со значениями `DisplayName`, `DisplayVersion`, `Publisher`, `InstallLocation`,
`DisplayIcon`, `UninstallString`, `EstimatedSize`, `NoModify`, `NoRepair` —
это стандартный механизм, через который Windows определяет список
установленных программ.

## Известные ограничения

- При попытке установить поверх уже запущенного приложения возможна ошибка
  `WinError 5 (Access Denied)` — нужно закрыть `Software3DViewer.exe` перед
  повторной установкой.
- Установщик и деинсталлятор требуют прав администратора (стандартное
  требование для записи в `Program Files` и `HKLM`).
