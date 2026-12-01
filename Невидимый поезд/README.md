## Невидимый поезд

Открываем папку с `docker-compose.yml` в VS Code. Запускаем контейнер, копируем файл `/files/server.py` из сервиса `flag-app` и открываем его в редакторе.

```powershell
docker compose up -d
docker compose cp flag-app:/files/server.py ./train-server.py
code ./train-server.py
```

В исходнике ищем переменную `FLAG`.

```python
FLAG = "KIWICON_CTF{DD94B1A9FD2DD062}"
```

Берём код из фигурных скобок и записываем его в формате нашего CTF.

**Флаг** - `ctf{DD94B1A9FD2DD062}`
