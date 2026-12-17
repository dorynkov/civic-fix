<!-- cursor-frontmatter
description: PowerShell в Cursor на Windows — кириллица и любой не-ASCII без BOM, удалённый скрипт, съеденный $, stderr при Stop, помощник-потомок, HTTP filename. Применяется всегда.
alwaysApply: true
-->

# PowerShell в Cursor: известные ловушки

Сводка ошибок, которые уже случались в этой среде (Windows + PowerShell). Перед каждой PowerShell-командой прогоняй соответствующий чеклист. Если попадаешь в ситуацию из списка — действуй по описанию, а не improvisируй.

## 1. Кириллица ломает парсер (inline и .ps1 без BOM)

Встроенные (inline) PowerShell-скрипты с кириллицей в строках **регулярно ломают парсер** из-за разногласий кодировок между терминалом Cursor, передаваемой строкой и тем, как PowerShell декодирует байты. Симптом — `ParserError`, `InvalidEndOfLine` или «кракозябры» в выводе вместо русских букв.

**Не пытайся «починить» inline-скрипт** (экранирование, `[Console]::OutputEncoding`, `-Encoding` и т.п.) — это хрупкий путь. Сразу выноси код в файл.

## Правило (кириллица)

1. **Если в PowerShell-команде есть кириллица** (строки, пути, сообщения, аргументы) — НЕ пиши её inline через `Shell`. Создай отдельный `.ps1` файл.
2. Файл **обязательно** в кодировке **UTF-8 with BOM** — это единственная кодировка, которую `powershell.exe` (Windows PowerShell 5.1) надёжно читает с кириллицей.
3. Кириллица в **путях** (например `C:\Users\Иванов\...`) — тоже триггер. Либо выноси в файл, либо передавай путь через переменную/параметр из файла.
4. Чистые ASCII inline-команды (`git status`, `npm install`, `ls`) — можно как обычно.

ВАЖНО: инструмент `Write` пишет файлы **без BOM**. Если через `Write` создан `.ps1` с кириллицей — он сломается в PS 5.1. После создания обязательно пересохрани с BOM (см. ниже).

## Как создавать .ps1 с BOM

В Cursor/VSCode: создай файл, внизу справа кликни на индикатор кодировки → **"Save with Encoding"** → **"UTF-8 with BOM"**. Попроси пользователя сделать это, либо используй инструмент записи файла + проверку.

Альтернатива — создать файл через PowerShell с гарантированным BOM:

```powershell
$script = @'
Write-Host "Привет, мир"
'@
[System.IO.File]::WriteAllText("script.ps1", $script, [System.Text.UTF8Encoding]::new($true))
```

Здесь `$true` в конструкторе `UTF8Encoding` включает BOM. ВАЖНО: эту команду можно запустить inline, потому что в ней **нет кириллицы** в литералах, попадающих в поток аргументов — русский текст берётся из heredoc, который PowerShell читает как исходник самого процесса. Но если есть сомнения — создавай файл снаружи.

## Проверка BOM

Перед запуском скрипта убедись, что BOM на месте:

```powershell
$bytes = [System.IO.File]::ReadAllBytes("script.ps1")
$bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
```

Должно вернуть `True`. Если `False` — кириллица сломается.

## Запуск скрипта

```powershell
powershell -ExecutionPolicy Bypass -File script.ps1
```

Не `-Command`, не `-EncodedCommand` без необходимости. `-File` читает файл по его фактической кодировке (BOM), а не по кодировке терминала.

## Примеры

### ❌ BAD — inline с кириллицей

```
powershell -Command "Write-Host 'Проверка завершена'"
```

Парсер может упасть или вывести кракозябры.

### ✅ GOOD — отдельный файл с BOM

`check.ps1` (UTF-8 with BOM):

```powershell
Write-Host "Проверка завершена"
```

Запуск:

```
powershell -ExecutionPolicy Bypass -File check.ps1
```

## 2. cmd-переменные `%APPDATA%`, `%LOCALAPPDATA%` не раскрываются в PowerShell

В PowerShell `%VAR%` — это **арифметическая операция** (остаток от деления), а не раскрытие переменной. В cmd эти переменные раскрываются, в PowerShell — нет. Реально встречавшийся баг: скрипт падал с `Backup not found: %APPDATA%\Cursor\...`, потому что `%APPDATA%` остался буквально в строке.

| Среда | Переменная окружения |
|-------|----------------------|
| cmd.exe | `%APPDATA%`, `%LOCALAPPDATA%`, `%USERPROFILE%`, `%TEMP%` |
| PowerShell | `$env:APPDATA`, `$env:LOCALAPPDATA`, `$env:USERPROFILE`, `$env:TEMP` |

### ❌ BAD

```powershell
$backup = "%APPDATA%\Cursor\User\globalStorage\state.vscdb.bak"
Test-Path "%LOCALAPPDATA%\Temp"
```

В PowerShell `%APPDATA%` не раскроется — путь будет буквально начинаться с `%APPDATA%`.

### ✅ GOOD

```powershell
$backup = Join-Path $env:APPDATA "Cursor\User\globalStorage\state.vscdb.bak"
Test-Path (Join-Path $env:LOCALAPPDATA "Temp")
```

Правило: в **любом** PowerShell-коде (inline, `.ps1`, `-Command`) используй исключительно `$env:NAME`. Если скопировал путь с `%...%` из cmd/документации — замени перед использованием. В `.cmd`/`.bat` обёртках, наоборот, `%...%` — правильно.

## 3. bash-синтаксис в PowerShell (`&&`, `||`, `2>$null`, `2>/dev/null`, `;` как сепаратор)

PowerShell — не bash. Многие привычные bash-конструкции либо не работают, либо работают не так. Реально встречавшиеся ошибки — `ls ... 2>/dev/null || echo "..."` (парсер падал: `||` «не является допустимым разделителем»), и `&&` в старом Windows PowerShell 5.1.

### ❌ BAD (bash-стиль)

```powershell
ls "C:\path" 2>/dev/null || echo "not found"
cd "C:\dir" && npm install && npm run build
```

### ✅ GOOD (PowerShell-стиль)

```powershell
# Подавление ошибок + проверка результата
Get-ChildItem "C:\path" -ErrorAction SilentlyContinue
if (-not (Test-Path "C:\path")) { "not found" }

# Последовательное выполнение (PS 7+: можно &&, но в 5.1 — нельзя)
cd "C:\dir"; npm install; npm run build

# Условное выполнение — через if/pipeline, а не && / ||
if ($?) { npm run build }
```

Шпаргалка соответствий:

| bash | PowerShell 5.1 |
|------|----------------|
| `cmd1 && cmd2` | `cmd1; if ($?) { cmd2 }` (в PS 7+ можно `cmd1 && cmd2`) |
| `cmd1 \|\| cmd2` | `cmd1; if (-not $?) { cmd2 }` |
| `2>/dev/null` | `-ErrorAction SilentlyContinue` |
| `2>$null` | `-ErrorAction SilentlyContinue` (предпочтительно) |
| `var=$(cmd)` | `$var = (cmd)` |
| `export VAR=val` | `$env:VAR = "val"` |
| `~` (home) | `$env:USERPROFILE` или `$HOME` |

В этой среде используется **Windows PowerShell 5.1** (`powershell.exe`, не `pwsh`). `&&`/`||` там **не работают как pipeline-операторы** — это синтаксическая ошибка. Пиши через `; if ($?)`.

## 4. Потеря скобок `}` при правках `StrReplace`

Реально встречавшийся баг: при последовательных правках `.ps1` через инкрементальные замены терялась закрывающая `}`, парсер падал с `MissingEndCurlyBrace` / «Отсутствует закрывающий знак "}" в блоке операторов».

### Меры

1. После **любой** правки `.ps1` через `StrReplace`/`Write` — проверяй синтаксис парсером, прежде чем запускать:

```powershell
$errs = $null
$null = [System.Management.Automation.Language.Parser]::ParseFile("<path>", [ref]$null, [ref]$errs)
if ($errs.Count -eq 0) { "OK" } else { $errs | ForEach-Object { "L$($_.Extent.StartLineNumber): $($_.Message)" } }
```

2. Если правишь блок с фигурными скобками (функция, `if`, `foreach`, `try`) — захватывай в `old_string` **весь** блок от открывающей до закрывающей скобки, а не только меняющуюся строку. Это снижает риск «оторвать» скобку.
3. Баланс скобок: после правки быстро проверяй количество `{` vs `}` в файле (хотя бы глазом или `[regex]::Matches($text,'\{').Count`).

## 5. Проверка кодировки файла после `Write`

Инструмент `Write`/`StrReplace` сохраняет UTF-8 **без** BOM. Для ASCII-файлов это безразлично, но `.ps1` с кириллицей в PS 5.1 без BOM читается как ANSI (Windows-1251) и ломается. Поэтому:

После создания/правки `.ps1` с не-ASCII — пересохраняй с BOM:

```powershell
$path = "<path>"
$content = [System.IO.File]::ReadAllText($path, [System.Text.Encoding]::UTF8)
[System.IO.File]::WriteAllText($path, $content, [System.Text.UTF8Encoding]::new($true))
# проверка
$b = [System.IO.File]::ReadAllBytes($path)
$b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF  # должно быть True
```

## 6. Не только кириллица: любой не-ASCII ломает `powershell.exe -File` без BOM

Windows PowerShell 5.1 читает скрипт без BOM как системную ANSI (часто Windows-1251). Ломается не только русский текст. Длинное тире `—`, «ёлочки», неразрывный пробел в комментарии или строке дают `ParserError` ещё до первой строки лога. Так падали `Restart-Transmitter.ps1` и `Get-XferCredentials.ps1`: процесс запустился и молча умер.

Правило: любой `.ps1`, в котором есть символ вне ASCII, сохранять как UTF-8 with BOM и перед запуском проверять байты `EF BB BF`. Чистый ASCII можно без BOM. После `Write` / `StrReplace` BOM пропадает — пересохранить явно через `UTF8Encoding($true)`.

## 7. Тело скрипта в удалённый PowerShell — не UTF-8 канал

`run_powershell` на трансмиттере, аргумент MCP и строка, собранная в консоли, портят кириллицу до того, как её увидит PowerShell. Симптом: вызов метода COM по русскому имени возвращает пустое значение, в тексте скрипта кракозябры.

- Имена и строки с кириллицей на удалённой стороне собирать из кодов: `[char]0x041E`.
- Либо положить `.ps1` с BOM на ту машину (`Copy-Item -ToSession`, filedrop) и запустить `-File`.
- Не вставлять русские литералы в JSON-аргумент удалённого скрипта.

## 8. Генератор скрипта не должен съедать `$`

Внешний PowerShell раскрывает `$` и `${...}` в двойных кавычках и в `python -c`. Так из `docker-compose` пропали значения `${FILEDROP_*}`.

Текст будущего скрипта писать только в одинарном here-string `@' ... '@` или сразу в файл. Не собирать его внутри `"..."` и не передавать через `python -c`.

**Тот же эффект у inline-команд агента** (2026-11-09). Строка `powershell -NoProfile -Command "$p = Get-ChildItem ..."` приходит в процесс уже без `$`: в терминале видно `foreach( in @(...))`, `Missing variable name after foreach`, `You must provide a value expression following the '+' operator`. `$matches[1]` превращается в `.Line` и даёт `Term '.Line' is not recognized`. Это не ошибка синтаксиса PowerShell — переменные съедены до запуска.

Признак: сообщение парсера указывает на **место переменной**, а сама переменная в тексте команды видна.

Лечение — то же, что в разделе 1: тело с `$` писать в `.ps1`/`.py` файл, а inline оставлять только ASCII-команды без переменных. Если файл всё же нежелателен, `$` собирать как `[char]0x24` — но это уже обход, а не решение.

## 9. `Stop` и stderr внешних программ

При `$ErrorActionPreference = 'Stop'` поток stderr от `taskkill`, `curl.exe` и других native-программ, перенаправленный через `2>&1`, становится завершающей ошибкой. Код выхода при этом теряется.

Для таких программ не смешивать stderr с потоком ошибок. Смотреть `$LASTEXITCODE`. Скрытый процесс `Stop-Process` без `-Force` не убивает. Для принудительной остановки — `taskkill.exe /F /PID`.

## 10. Помощник, который гасит родителя, не должен быть его потомком

Скрипт перезапуска, запущенный как дочерний процесс, умирает вместе с тем процессом, который он останавливает, и не успевает запустить новый. Запуск — через `schtasks /Run` или `cmd /c start`, с логом в файл, не с `stdio: ignore`.

Успех — новый PID, которого не было до остановки. Живой старый PID — это не успех.

## 10a. `Select-Object -First N` убивает upstream и портит код выхода

`... | Select-Object -First 15` в PowerShell — не «взять первые 15 строк», а **остановить конвейер** после 15 элементов: upstream-процесс получает broken pipe и завершается с ненулевым кодом (`4294967295` / `-1`, `0xC000013A`).

Реально встречалось: `docker compose run --rm ... python slice-only.py | Select-Object -First 15` отработал 60 минут и **успешно сделал работу** (24 301 слайс, состояние консистентно), но задача была помечена как error. Проверка по факту (`index_state.json`, файлы на диске) показала успех.

Правила для долгих команд (`docker compose run/up`, индексация, сборка, бэкап):

- **не** ставить в конец `Select-Object -First N` — писать в файл: `... > C:\Temp\run.log 2>&1`, потом `Get-Content ... -Tail 20`;
- либо `| Tee-Object -FilePath <log>` без усечения;
- успех проверять по **артефактам** (файлы, состояние, размер), а не только по коду выхода;
- код `4294967295`/`-1` у долгой команды — повод проверить результат, а не сразу повторять.

## 11. HTTP-заголовки не принимают кириллицу

`Content-Disposition: filename="отчёт.cfe"` даёт `ERR_INVALID_CHAR` и ответ 500. В `filename` оставлять ASCII (не-ASCII заменять на `_`). Настоящее имя передавать как `filename*=UTF-8''` с percent-encoding.

## 12. `Start-Process -ArgumentList` в 5.1 не ставит кавычки

Массив аргументов с пробелами и кавычками склеивается криво. Одна строка аргументов с явными кавычками или `ProcessStartInfo.Arguments`.

## 13. То, что уже ломалось в чатах AdminTools

Среда по умолчанию — Windows PowerShell 5.1 (`powershell.exe`), не `pwsh`.

- `Start-Process` в 5.1 не имеет `-LiteralPath`. Так падал `Toggle-DbAnd1C.bat`: UAC не открывался. Писать `-FilePath`. Если аргументов нет, параметр `-ArgumentList` не передавать: пустой `'%*'` тоже роняет запуск.
- Не называть свои переменные и параметры как автоматические: `$Host`, `$PID`, `$HOME`, `$Error`, `$Args`, `$input`. Конфликт с `$Host` уже останавливал деплой. Отдельный повтор в двух чатах <project>: параметр с именем **`$args`** — это автоматическая переменная, значение приходит пустым.
- Не называть переменные русскими словами, которые в BSL являются **ключевыми словами**: `$И`, `$ИЛИ`, `$НЕ`, `$В`, `$Выбор`, `$Тогда`. Такая переменная либо не создаётся, либо ломает вставку кода в модуль. Для 1С-идентификаторов — латиница или осмысленный префикс (`$vИмя`, `$qВ`), но не голое ключевое слово.
- `Set-Content -Encoding UTF8` и `Out-File` в 5.1 пишут не тот UTF-8, который ждёт Node. `Out-File` без `-Encoding` — это UTF-16. `Set-Content -Encoding UTF8` добавляет BOM. JSON и тело для Node писать через `[System.IO.File]::WriteAllText($path, $text, (New-Object System.Text.UTF8Encoding $false))`. Скрипт `.ps1` — наоборот, с BOM.
- `ConvertTo-Json -Compress` в 5.1 портит часть объектов. Для файла, который читает Node, вызывать `ConvertTo-Json -InputObject $obj -Depth 10` без `-Compress`.
- Коммит из PowerShell не собирать bash-heredoc (`git commit -m "$(cat <<EOF"`). Сообщение — here-string PowerShell: `$msg = @"..."@`.
- Не «лечить» кириллицу вырезанием всех не-ASCII из рабочего скрипта. Лечение — BOM и `-File`. ASCII-only оправдан только там, где потребитель не PowerShell: HTTP-заголовок, JSON-аргумент удалённого MCP, имя в канале без UTF-8.

## Чеклист перед каждой PowerShell-командой

**Кодировка / кириллица:**
- [ ] В команде, пути или тексте `.ps1` есть кириллица или любой не-ASCII (тире, кавычки)? → файл, не inline
- [ ] `.ps1` сохранён как **UTF-8 with BOM** (байты `EF BB BF`)
- [ ] Удалённый скрипт не содержит русских литералов; имена собраны из `[char]` или лежат в файле с BOM на той машине
- [ ] Текст скрипта собран в `@' '@`, не в двойных кавычках и не в `python -c`
- [ ] Запуск через `-File`, не `-Command`
- [ ] После прогона сверь, что русские буквы в выводе читаются правильно

**Синтаксис:**
- [ ] Нет `%VAR%` (cmd-стиль) — только `$env:VAR`
- [ ] Нет bash-конструкций `&&`, `||`, `2>/dev/null`, `2>$null` — используй `;`, `if ($?)`, `-ErrorAction SilentlyContinue`
- [ ] `Start-Process` через `-FilePath`, не `-LiteralPath`; пустой `-ArgumentList` не передавать
- [ ] Свои переменные не называются `$Host`, `$PID`, `$HOME`, `$Error`, `$Args`
- [ ] JSON/текст для Node — UTF-8 без BOM (`WriteAllText` + `UTF8Encoding $false`); `.ps1` — с BOM
- [ ] `git commit` — here-string PowerShell, не bash `<<EOF`
- [ ] В среде PS 5.1 (`powershell.exe`) — `&&`/`||` запрещены; только в `pwsh` 7+ допустимы
- [ ] Долгая команда (`docker compose run/up`, индексация, бэкап) не заканчивается `Select-Object -First N` — писать в файл; успех проверять по артефактам

**После правок `.ps1`:**
- [ ] Прогнал `Parser::ParseFile` — 0 ошибок
- [ ] Баланс `{`/`}` сохранён

**Удалённые команды (`ssh`):**
- [ ] Here-string `@' '@` в `| ssh … bash -s` нормализован: `.Replace("`r`n","`n")`
- [ ] Аргументы `ssh` в **одинарных** кавычках PowerShell; `|`, `;`, `$( )` внутри — bash-овые, не PowerShell
- [ ] `docker inspect --format '{{…}}'` не собирается двойными кавычками PowerShell
- [ ] Фоновый туннель `ssh -f`: код выхода игнорируется (всегда `-1`), проверка — `curl` к порту; для доступа из контейнеров `-L 0.0.0.0:порт:...`

## Самопроверка агента

Признаки надвигающейся ошибки — **СТОП** при любом из них:

- Собираешься написать inline PowerShell с кириллицей → выноси в `.ps1` с BOM.
- Начинаешь экранировать кавычки вокруг русских слов → то же самое.
- Думаешь «добавлю `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`» → это хак, лучше `.ps1` с BOM.
- Видишь в терминале `??` или иероглифы вместо букв → проблема с кодировкой, проверь BOM.
- Пишешь `%APPDATA%` или `%LOCALAPPDATA%` в PowerShell → замени на `$env:APPDATA` / `$env:LOCALAPPDATA`.
- Используешь `&&`/`||`/`2>/dev/null` в PowerShell-команде → перепиши на `; if ($?)` / `-ErrorAction SilentlyContinue`.
- После `StrReplace` в `.ps1` не проверил синтаксис → прогони `Parser::ParseFile` перед запуском.
- Создал `.ps1` через `Write` и в нём есть кириллица → пересохрани с BOM.
- В `.ps1` есть длинное тире, кавычки-ёлочки или другой не-ASCII, а BOM не проверен → пересохрани с BOM и прогони `ParseFile`.
- Кириллица попала в тело скрипта для удалённого `run_powershell` / WinRM → замени на `[char]0xNNNN` или на файл с BOM на той машине.
- Собираешь скрипт внутри двойных кавычек или `python -c` и в тексте есть `$` → перенеси в `@' '@`.
- Помощник останавливает собственный родительский процесс → запускай его через `schtasks` или `cmd /c start`, успех только по новому PID.
- Русское имя файла уходит в HTTP-заголовок `filename="..."` → ASCII-имя плюс `filename*`.
- Пишешь `Start-Process -LiteralPath` → в 5.1 этого параметра нет, используй `-FilePath`.
- Назвал переменную `$Host` или `$PID` → переименуй.
- Кладёшь JSON через `Set-Content -Encoding UTF8` или `Out-File` → для Node пиши `WriteAllText` без BOM.
- Ставишь `Select-Object -First N` в конец долгой команды → пиши в файл, успех проверяй по артефактам.
- Собираешь `@' '@` и отдаёшь в `| ssh … bash -s` без `.Replace("`r`n","`n")` → bash получит `\r`.
- Проверяешь фоновый `ssh -f` по коду выхода → он всегда `-1`; проверяй `curl` к порту.


## 14. CF / form patches with Cyrillic (1C dumps) — prefer Python

When editing or generating patches under `1c/cf/**` or `tasks/**/1c/**` that contain Cyrillic metadata names (`Задание`, `ДействиеВыполнить`, …):

1. Prefer a **Python 3 UTF-8** script (no BOM required for Python) over a `.ps1` that embeds those names.
2. If you must use `.ps1`, write UTF-8 **with BOM** and run `-File` (sections 1 / 5 / 6).
3. Do not use bash heredoc (`python <<'PY'`) in Windows PowerShell — write a `.py` file and run `python path\to\script.py`.

Evidence: gtlab gt-053 (2026-10-20) — Write→`.ps1` without BOM broke; Python UTF-8 patch succeeded.

## 15. 1C COM from PowerShell: Cyrillic properties silently return NULL

Direct property access on a 1C COM object (`$conn.Метаданные`, `$conn.Константы`) **returns `$null` without any error**. The connection itself is fine — `Connect()` succeeds, English aliases work. Symptom: `configName=` empty, then `You cannot call a method on a null-valued expression`.

Root cause is not credentials or COM registration — it is the property-binding path for non-ASCII names.

**Working pattern:**

```powershell
$com  = [System.__ComObject]
$md   = $com.InvokeMember('Метаданные', 'GetProperty', $null, $conn, $null)
$mc   = @($com.InvokeMember('Константы', 'GetProperty', $null, $md, $null))
$vc   = @($com.InvokeMember('Константы', 'GetProperty', $null, $conn, $null))
$name = [string]($com.InvokeMember('Имя', 'GetProperty', $null, $mc[$i], $null))
$val  = $com.InvokeMember('Получить', 'InvokeMethod', $null, $vc[$i], $null)
```

Traps in that snippet:

1. **Dot, not double colon.** `[System.__ComObject]::InvokeMember(...)` → `MethodNotFound` (`InvokeMember` is an *instance* method of `Type`). Always `$com.InvokeMember(...)` where `$com = [System.__ComObject]`.
2. **`Константы` is `System.Object[]`**, index-aligned with `$md.Константы`. There is no name indexing — walk the metadata array and match `Имя`.

**English aliases are unreliable** on RU platform builds: `Metadata`/`Constants` may return a nested array and `Count` then explodes into `1 1 1 1 …`. Use Russian names, built from codes when the payload must stay ASCII (section 7):

```powershell
$pMd = ([char]1052+[char]1077+[char]1090+[char]1072+[char]1076+[char]1072+[char]1085+[char]1085+[char]1099+[char]1077)  # Метаданные
```

3. **`РасширенияКонфигурации` на этой сборке бесполезен для инвентаря.** `Получить()` требует
   аргумент-`Структуру` (`Несоответствие типов (параметр номер '1')`), а `Создать()`/`Новый()`
   недоступны через `InvokeMember` (`DISP_E_UNKNOWNNAME`). Элемент коллекции — `System.__ComObject`
   без свойства `Имя`/`Версия`/`Активно` даже при русских именах. Инвентарь расширений брать
   `DumpCfg … -Extension "<Имя>"` (файл с именем расширения — доказательство) или `ibcmd extension list`.

4. **`$ib.InvokeMember(...)` не существует** — `MethodNotFound`. `InvokeMember` есть у
   `[System.__ComObject]`, поэтому держите один `$com = [System.__ComObject]` и вызывайте
   `$com.InvokeMember(..., $ib, ...)`.

5. **`ПользователиИнформационнойБазы.Создать()` не существует** — метод `СоздатьПользователя()`
   (ошибка та же `DISP_E_UNKNOWNNAME`). Порядок создания пользователя ИБ:

```powershell
$users = $com.InvokeMember('ПользователиИнформационнойБазы','GetProperty',$null,$ib,$null)
$new   = $com.InvokeMember('СоздатьПользователя','InvokeMethod',$null,$users,(,[object[]]@()))
$com.InvokeMember('Имя','SetProperty',$null,$new,[object[]]@('MCPUser'))      # not (,[object[]])
$com.InvokeMember('Пароль','SetProperty',$null,$new,[object[]]@($pwd))
$roles = $com.InvokeMember('Роли','GetProperty',$null,$new,$null)
$role  = $com.InvokeMember('Найти','InvokeMethod',$null,$mdRoles,[object[]]@('ПолныеПрава'))
$com.InvokeMember('Добавить','InvokeMethod',$null,$roles,[object[]]@($role))
$com.InvokeMember('Записать','InvokeMethod',$null,$new,(,[object[]]@()))
```

`ПолучитьПользователей()` возвращает ровно `Count` объектов; проверять наличие по `Имя`,
а не наличием метода `Найти`.

## 16. Writing into 1C COM: pass a scalar, never an array

`$obj.Установить(@('10.9.0.2'))` does **not** fail — PowerShell marshals the array and the constant receives the literal string `COMSafeArray`. The value looks "written" but is garbage; the product then reports `ELicenceNotFound`.

```powershell
# correct — scalar
[void]$com.InvokeMember('Установить','InvokeMethod',$null,$obj,(,[object[]]@('10.9.0.2')))
[void]$com.InvokeMember('Установить','InvokeMethod',$null,$obj,(,[object[]]@([int]20402)))
```

`(,[object[]]@(...))` exists only to stop PowerShell unrolling the **method argument list**. The array element must be the value itself. Always read back (`Получить`) and check the type — `type=String len=8` is fine, `value=[COMSafeArray]` is the bug.

**The same trap from the other side: `SetProperty`.** `InvokeMember('Имя','SetProperty',$null,$obj,(,[object[]]@('MCPUser')))`
does not throw — the user is written with the literal name `COMSafeArray`, and every later
lookup by name fails. Verified 2026-11-09: 30 user objects, none named `MCPUser`, one named
`COMSafeArray` with the intended 5 roles.

| Call | Correct argument form |
|---|---|
| `GetProperty` / `SetProperty` (value is one scalar) | `[object[]]@($value)` — **no** leading comma |
| `InvokeMethod` (argument list must not unroll) | `(,[object[]]@($arg1, $arg2))` |

After any write, read the property back **as a string** and compare:
`[string]$com.InvokeMember('Имя','GetProperty',$null,$obj,$null)` must equal what you wrote.
A `COMSafeArray` value reads back as the literal `COMSafeArray`, and an empty name reads as `''`.

## 17. `run_powershell` payload size: base64 is silently truncated

Long inline scripts / base64 blobs pasted into a remote `run_powershell` call get **cut off silently** — no error, wrong file. Observed: 14 KB b64 arrived as 14 226 chars with a broken tail; `FromBase64String` then failed or produced a corrupt file.

Rules:

1. After any push, verify **length and SHA256** on the far side, not just "ok".
2. Keep the payload small; for anything over a few KB, generate an **ASCII-only** script (Cyrillic via `[char]0xNNNN`, section 15) — it survives transport intact.
3. Binaries (`.epf`, `.cfe`, `.exe`) never travel through the MCP text channel — use LAN TCP, HTTP between hosts, or filedrop.

## 18. Do not name a function after a built-in alias

`function GP { ... }` is shadowed by the `gp` alias for `Get-ItemProperty` — the call resolves to the alias and fails with `Cannot find path '…\System.__ComObject'`. Same class of bug: `CP`, `W`, `LS`, `RM`.

Use explicit verbs and a suffix: `Get-ComProp`, `Invoke-ComMethod`, `Write-ReportLine`. Check with `Get-Alias <name>` before inventing a short name.

## 19. `if` is a statement: it needs `$( )` or its own line

Inside an expression PowerShell 5.1 rejects a bare `if`:

```powershell
# ParserError
$s = $a + if ($ok) { 'OPEN' } else { 'NO' }

# correct
$s = $a + $(if ($ok) { 'OPEN' } else { 'NO' })
```

Also: when a one-liner joins statements with `;`, a missing separator before `if` / `$x+=` produces `Неожиданная лексема "if"` / `"$res+="`. Keep compound blocks on separate lines in a `.ps1` rather than compressing them.

## 20. Move files between hosts by publishing to IIS, not by guessing shares

When two hosts have no SMB (445) between them but both reach IIS on port 80:

```powershell
# on host A
Copy-Item .\payload.exe 'C:\inetpub\wwwroot\_tx_tmp\' -Force
# on host B
Invoke-WebRequest 'http://<hostA>/_tx_tmp/payload.exe' -OutFile .\payload.exe -UseBasicParsing
# on host A — mandatory cleanup
Remove-Item 'C:\inetpub\wwwroot\_tx_tmp' -Recurse -Force
```

Verify SHA256 after the copy and delete the temp folder — a leftover `_tx_tmp` under `wwwroot` is an exposed artifact.

## 21. Replacing a service binary / config that the session runs through

Stopping the service kills the very session executing the script. Never do the swap inline:

1. Write a `.cmd`/`.ps1` that stops the service, copies with backup, restores on size mismatch, starts it again.
2. Trigger it detached — `schtasks /create … /ru SYSTEM` + `schtasks /run`, or `cmd /c start`.
3. Poll afterwards: service `Running`, new file size/SHA256, and the feature's own health endpoint.

Evidence: 2026-10-28, swapping `McpTransmitter.exe` on a remote host (`n1Cv8arh`) — inline stop would have severed the transport needed to verify the result.

## 22. A foreign `.ps1` may be saved without BOM — fix the file, do not work around it

Tooling that ships in other repos (kit scripts, vendor scripts) sometimes carries Cyrillic and was saved **without** BOM. `powershell.exe -File` then reads it as ANSI and dies with `Unexpected token` / `Missing expression` on the first Cyrillic literal — the script never reaches line 1.

```powershell
$b = [IO.File]::ReadAllBytes($p)
$hasBom = $b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF
```

Fix: back up, decode UTF-8, rewrite with BOM, then confirm with the parser before running:

```powershell
$errs = $null
$null = [System.Management.Automation.Language.Parser]::ParseFile($p, [ref]$null, [ref]$errs)
if ($errs.Count) { $errs | ForEach-Object { "L$($_.Extent.StartLineNumber): $($_.Message)" } }
```

Do not "solve" it by copying the script body into an inline command — the same encoding path breaks again.

## 23. `Set-StrictMode -Version Latest` + `$LASTEXITCODE` after a PowerShell call

`$LASTEXITCODE` is set only by a **native** command. After `& SomeScript.ps1` it may be undefined, and under `StrictMode` reading it throws `The variable '$LASTEXITCODE' cannot be retrieved because it has not been set`.

```powershell
& $someScript -Direction ToCursor
$code = if (Test-Path variable:LASTEXITCODE) { $LASTEXITCODE } else { 0 }
if ($code -ne 0) { throw "script failed (exit $code)" }
```

For `robocopy` the opposite holds — it always sets `$LASTEXITCODE`, and its success range is `0..7` (`-ge 8` is the failure test).

## 24. BOM ломает frontmatter `.mdc` — правило молча перестаёт работать

Обратная сторона §1. Для PowerShell BOM **нужен**, для Markdown и Cursor-правил —
**запрещён**.

Если `.mdc` начинается с BOM (`EF BB BF`), первая строка для парсера Cursor — не
`---`, а `\ufeff---`. Frontmatter не распознаётся, правило деградирует до
«manual»: применяется только когда его явно упомянут через `@`. Ошибки нет —
правило просто исчезает из контекста.

### Как это выглядело на практике (2026-11-04)

| Где | Файлов с BOM |
|---|---|
| comol base (`vendor/base-comol`) | **0** |
| наш kit overlay (`stendo-dev-kit/overlay`) | 10 правил + 2 команды + 8 скиллов |
| `openspec-kit/overlay` | 2 правила |
| `gtlab` / `<project>` / `faseliti` / `ermolino` | 17 / 13 / 7 / 2 |

Симптом: «правила перестали работать», `/caveman` и другие инструменты не
подхватываются. Особенно коварно, что два наших правила (`getconfigfiles`,
`mcp-first-search`) **заменили** comol-версии с рабочим description — то есть
сломали и то, что работало.

### Правило

| Файл | BOM |
|---|---|
| `.ps1` с кириллицей | **нужен** (UTF-8 with BOM) |
| `.mdc`, `.md`, `SKILL.md` | **нельзя** (UTF-8 без BOM) |
| JSON для Node | нельзя |

### Проверка и починка

```powershell
# в ките
python scripts/housekeeping/strip_md_bom.py --roots overlay rules

# в проекте (только .cursor — полный обход проекта слишком долгий)
python scripts/housekeeping/strip_md_bom.py `
  --roots .cursor\rules .cursor\commands .cursor\skills --apply
```

Быстрая проверка первых байт:

```powershell
$b = [System.IO.File]::ReadAllBytes($path)
if ($b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF) { "BOM -> frontmatter сломан" }
```

После правки — проверить, что frontmatter парсится:

```powershell
$t = Get-Content -LiteralPath $path -Raw -Encoding UTF8
if ($t -notmatch '^---') { "frontmatter не распознан" }
```

### Почему это повторилось

`Write`/`StrReplace` сохраняют файл так, как требует окружение; при копировании
из PowerShell (`Set-Content -Encoding UTF8`) BOM добавляется автоматически.
Для `.md`/`.mdc` всегда использовать `UTF8Encoding($false)`:

```powershell
[System.IO.File]::WriteAllText($path, $text, (New-Object System.Text.UTF8Encoding $false))
```

## 25. Mass path rewrite of .ps1 / BSL (stendo cutover 2026-11-26)

Bulk `[IO.File]::ReadAllText` / `WriteAllText` **without** an explicit UTF-8 encoding on
scripts that contain Cyrillic (or em dashes) corrupts the file: PowerShell then reports
`ParserError` / mojibake (`вЂ"`, `в†'`). Evidence: `stendo-mcp-ib/install/_McpLib.ps1`
and sibling install scripts after a personal→stendo path purge.

### Rules

1. Prefer **ASCII-only** string replaces for path remaps (`C:\AdminTools` → `E:\AdminTools`,
   `personal\1c-*` → `stendo\stendo-*`) via Python `Path.read_text/write_text(encoding="utf-8")`
   or PowerShell `UTF8Encoding` **with BOM** for `.ps1`.
2. After any mass edit of `*.ps1`: run `Parser::ParseFile` on **every** touched script; zero errors
   before commit.
3. Do not use default `[IO.File]::WriteAllText($path, $text)` (no encoding) on Cyrillic `.ps1`/BSL.
4. Name-only replaces (`1c-ib-mcp` → `stendo-mcp-ib`) **after** full-path replaces, then sample-review —
   otherwise you get `personal\stendo-mcp-ib`.

## 26. Инлайн-команда через Shell-инструмент — почти всегда неверный путь

Майнинг <project> (49 чатов, 2026-12-02) дал 41 чат с PowerShell-ошибками, причём **все** они прошли
через `powershell -Command "…"` / инлайн-строку, а не через файл. Три отдельных механизма ломают
одну и ту же строку:

1. **`$` съедается до PowerShell** — `foreach( in @(...))`, `Missing variable name`, `'.Line' is not
   recognized`. Это не ошибка синтаксиса: переменные вырезаны транспортом (§8).
2. **Кириллица приходит как ANSI/Win-1251** — `ParserError`, `InvalidEndOfLine`, кракозябры (§1, §6).
3. **Bash-синтаксис** — `&&`, `||`, `2>$null`, `2>/dev/null`, heredoc `<<'EOF'` (§3). В Windows
   PowerShell 5.1 `&&`/`||` — синтаксическая ошибка.

### Правило

| Условие | Действие |
|---|---|
| В команде есть `$`, `${…}`, `$(…)` | Файл `.ps1`, запуск `-File` |
| В команде есть любой не-ASCII (кириллица, `—`, «ёлочки») | Файл `.ps1`, UTF-8 with BOM, `-File` |
| Нужен heredoc / многострочный блок | Файл, не heredoc |
| Команда чисто ASCII и без `$` (`git status`, `Get-ChildItem -Path X`) | Инлайн допустим |

Писать файл — `Write` (UTF-8 без BOM) → **пересохранить с BOM** → `Parser::ParseFile` → `-File`.
Для Python-скриптов BOM не нужен; для `.mdc`/`.md` — наоборот, запрещён (§24).

### Почему «починить экранированием» не работает

Экранирование увеличивает число уровней разбора (Shell-инструмент → cmd → powershell → скрипт).
Каждый уровень может снять один слой кавычек или `$`. Успешный запуск после третьей попытки — это
не признак, что конструкция верна, а признак, что совпали кодировки. Файл убирает все уровни, кроме
одного.

## 27. `ssh` из PowerShell: CRLF в heredoc и «съеденные» кавычки

Два разных класса поломок, оба реально случались при работе с VPS. Раньше жили только в
AdminTools; перенесены в SSOT, потому что ломаются в любом проекте, который правит сервер по ssh.

### 27a. Here-string `@' '@` через `| ssh` добавляет CRLF

PowerShell собирает строки here-string с `\r\n`. Если отдать их в `ssh host bash -s`, bash увидит
`\r` в конце каждой строки. Симптомы — невнятные и не похожие на проблему кодировки:

```
tail: option used in invalid context -- 1
unknown shorthand flag: '\r' in -
cat: '/opt/facility-pptp/docker-compose.yml'$'\r': No such file or directory
```

**Правило:** для `| ssh … bash -s` нормализовать переводы строк.

```powershell
@'
line1
line2
'@.Replace("`r`n", "`n") | ssh -o BatchMode=yes host bash -s
```

Либо, если команд немного, — одна строка в двойных кавычках PowerShell без heredoc.
Не «лечить» это добавлением `2>/dev/null` или переносом в `sh -c` — корень в `\r`.

### 27b. PowerShell парсит `|`, `;`, `$`, `\"` внутри двойных кавычек

Двойные кавычки PowerShell — интерполируемая строка: `|` после них становится **конвейером
PowerShell**, а не bash, и внешняя программа получает обрезанный аргумент.

Реально встречавшиеся ошибки:

```
Не удалось загрузить модуль "ppp".          # из grep -E "facility0|ppp"
Отсутствует имя свойства после оператора ссылки.   # из ip route | grep ...
```

**Правило:** аргументы `ssh` держать в **одинарных** кавычках PowerShell и экранировать внутренние
одинарные кавычки удвоением; либо писать удалённый скрипт в файл (`.sh` с LF) и запускать
`ssh host 'bash -s' < script.sh`.

```powershell
# BAD — PowerShell разберёт | как свой конвейер
ssh host "docker exec c sh -c 'ip addr | grep ppp'"

# GOOD — одинарная строка PowerShell, кавычки внутри свои
ssh host 'docker exec c sh -c ''ip addr | grep facility0'''

# GOOD — многострочно, через файл с LF
ssh host 'bash -s' < .\remote-check.sh
```

Тот же корень ломал `curl.exe -w \"...\"`: PowerShell снимает `\"`, и `curl` видит
`Port number was not a decimal number between 0 and 65535`.

### 27c. `docker inspect --format '{{...}}'` через PowerShell

`{{ }}` и вложенные кавычки в `--format` переживают передачу плохо. Либо одинарные кавычки
PowerShell снаружи, либо `docker inspect -f '{{.State.Status}}'` в файле-скрипте.
Симптом поломки — `failed to parse template` / `no such object: exit={{.State.ExitCode}}`.

### 27d. `ssh -f` (туннель в фон) всегда даёт ненулевой код в PowerShell

`ssh -f -N -L` форкается в фон и печатает `Warning: Permanently added ... to the list of known
hosts` в stderr. В PowerShell это становится завершающей ошибкой, а код выхода приходит
`4294967295` (`-1`) — **даже когда туннель поднялся и работает**. Проверка на живом стенде:
две команды подряд «упали», обе установили порт, `curl` к нему отвечал 200.

Правило: для фоновых туннелей **не смотреть на код выхода**. Проверять только результат:

```powershell
& ssh -i $key -p <port> -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL `
    -C -f -N -L 18080:127.0.0.1:8090 root@<ip> 2>$null
Start-Sleep -Seconds 8
curl.exe -s -m 10 -o NUL -w "%{http_code}`n" http://127.0.0.1:18080/health
```

Если порт отвечает `200` — туннель есть, «ошибка» не настоящая. `Get-NetTCPConnection -LocalPort`
на Windows-OpenSSH туннель **не видит** (сокет создаётся в другом стеке) — тоже не признак отказа;
ориентир только на `curl`/`netstat -ano`.

Чтобы туннель был доступен **контейнерам Docker**, слушать нужно все интерфейсы:
`-L 0.0.0.0:18080:127.0.0.1:8090`. С `-L 18080:...` привязка идёт к `127.0.0.1`, и из контейнера
`host.docker.internal:18080` недоступен.

