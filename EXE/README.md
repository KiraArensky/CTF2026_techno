## EXE

В `reverse.exe` флаг хранится как печатная строка. Читаем файл как байты, извлекаем последовательности печатных ASCII-символов и ищем среди них `ctf{`. Скрипт запускаем из папки с `reverse.exe`.

```python
import re
from pathlib import Path

data = Path("reverse.exe").read_bytes()

for match in re.findall(rb"[\x20-\x7E]{4,}", data):
    if b"ctf{" in match:
        print(match.decode("ascii"))
```

**Флаг** - `ctf{6aby_ReVer$e}`
