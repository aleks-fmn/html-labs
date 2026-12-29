## Практическое задание №2.6 "Форматирование текста Web-страницы"

**Цель:**  научиться разделять экран на несколько областей согласно сценарию (с помощью фреймов)

### Ход выполнения работы:

Ниже представлен листинг файлов:

- "index.html" - главный файл web-страницы
- "page1.html" - содержит фрейм с приветствием
- "page2.html" - содержит фрейм с пунктами меню
- "page3.html" - содержит фрейм с основным контентом

Листинг 1 - "index.html"
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//RU" "http://www.w3.org/TR/html4/frameset.dtd">
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frames</title>
</head>
<frameset FRAMEBORDER=1 BORDER=2 ROWS=150,*>
    <frame SCROLLING="YES" NORESIZE SRC="./page1.html" NAME="CONGRATS">
        <frameset FRAMEBORDER=1 BORDER=2 COLS=150,*>
            <frame SCROLLING="YES" NORESIZE SRC="./page2.html" NAME="MENU">
            <frame SCROLLING="YES" NORESIZE SRC="./page3.html" NAME="CONTENT">
        </frameset>
</frameset>
</html>
```

Строка

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//RU" "http://www.w3.org/TR/html4/frameset.dtd">
```

указывает браузеру, что он имеет дело с фреймами, эта строка кода является обязательной


Листинг 2 - "page1.html"
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//RU" "http://www.w3.org/TR/html4/strict.dtd">
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Content-Type">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Приветствие</title>
</head>
<body>
    <h1>Приветствие</h1>
</body>
</html>
```

Листинг 3 - "page2.html"
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//RU" "http://www.w3.org/TR/html4/strict.dtd">
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Content-Type">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Навигация</title>
</head>
<body>
    <p>Меню</p>
    <ul>
        <li>Элемент 1</li>
        <li>Элемент 2</li>
        <li>Элемент 3</li>
    </ul>
</body>
</html>
```


Листинг 4 - "page3.html"
```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//RU" "http://www.w3.org/TR/html4/strict.dtd">
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Content-Type">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Содержание</title>
</head>
<body>
    <p>Если web-страница разделена на несколько областей, то поздавляю с успешным созданием фреймов</p>
</body>
</html>
```

Скриншот полученной web-страницы представлены ниже

![Рисунок 1](./images/lab6-index.png)

### Ответы на вопросы

1. Что такое фреймы? Для чего они используются?

    Сайты с фреймами встречаются достаточно редко, но изучение HTML было бы неполным без рассмотрения темы о фреймах. К тому же фреймы в каком-то смысле заняли свою нишу и применяются для систем администрирования и справки. Там, где недостатки фреймов не имеют особого значения, а преимущества наоборот, активно востребованы.
    Тег `<frameset>`, который заменяет тег `<body>` в документе и применяется для разделения экрана на области. Внутри данного тега находятся теги `<frame>`, которые указывают на HTML-документ, предназначенный для загрузки в область
