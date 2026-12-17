# PowerShell на Windows (ядро)

Среда по умолчанию — Windows PowerShell 5.1 (`powershell.exe`), не `pwsh`.
Перед любой нетривиальной командой (кириллица, `$`, BOM, `.ps1`, SSH, Docker, COM 1С) загрузи скилл `powershell-windows` — там полные правила и примеры.

- В команде есть кириллица или любой не-ASCII (`—`, «ёлочки») → только `.ps1` в **UTF-8 with BOM** и запуск `powershell.exe -NoProfile -ExecutionPolicy Bypass -File <path>`. Не чинить inline-команды экранированием или `[Console]::OutputEncoding`.
- Не использовать `&&`, `||`, `2>/dev/null` — только `;`, `if ($?)`, `-ErrorAction SilentlyContinue`.
- Вместо `%APPDATA%`, `%TEMP%`, `%USERPROFILE%` — `$env:APPDATA`, `$env:TEMP`, `$env:USERPROFILE`.
- `Start-Process` — только `-FilePath` (в 5.1 нет `-LiteralPath`); пустой `-ArgumentList` не передавать.
- Не называть свои переменные `$Host`, `$PID`, `$HOME`, `$Error`, `$Args`, `$input` и ключевыми словами BSL (`$И`, `$В`, `$Не`).
- Тело скрипта с `$` или кириллицей писать в файл (`.ps1` с BOM / `.py` UTF-8), не в inline `python -c` или heredoc.
- Долгие команды не завершать `Select-Object -First N` (убивает upstream): писать вывод в `temp/<задача>/run.log` и читать хвост.
- Убивать только свои PID (`Start-Process -PassThru`); никогда не гасить все `1cv8*` / `python*` / `node*` по имени образа.
- Docker: запрещены `prune`, `volume rm`, `down -v`, `wsl --unregister` и uninstall Docker Desktop без явного разрешения и бэкапа VHDX на другой диск.
