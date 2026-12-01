## 3 лишний

Условие говорит, что две картинки объединили в одну. Тройка в названии подсказывает проверить три цветовых канала RGB. Младший бит канала (LSB) почти не влияет на видимый цвет, поэтому в нём можно спрятать второе изображение.

Берём младший бит каждого канала через `& 1`. Умножаем его на 255, чтобы скрытое изображение стало видно.

```python
from PIL import Image

image = Image.open("cube1710-30.png").convert("RGB")
result = Image.new("RGB", image.size)

for x in range(image.width):
    for y in range(image.height):
        r, g, b = image.getpixel((x, y))
        result.putpixel(
            (x, y),
            ((r & 1) * 255,
             (g & 1) * 255,
             (b & 1) * 255),
        )

result.save("result.png")
```

На полученном изображении виден замок, переводим на английский - это _castle_.

**Флаг** - `ctf{castle}`
