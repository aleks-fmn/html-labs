## Практическое задание №2.7 "Создание форм"

**Цель:** научиться создавать различные элементы форм.

### Ход выполнения работы:

Для того, чтобы создать различные виды форм достаточно создать следующие блоки кода

- Текстовое поле

```html
<h2>Текстовое поле</h2>
<form>
    <h3>Введи текст
        <textarea name="ключевое слово" rows=5 cols=30>Область для ввода текста
        </textarea>
    </h3>
    <input type="reset" value="очистка">
</form>
```

Результат представлен на скриншоте ниже

![](./images/lab7-text-area.png)

- Раскрываюийся список

```html
<h2>Раскрываюийся список</h2>
<p>Выберите:
    <select size=1>
        <option selected value=1> Первый </option>
        <option value=2>Второй </option>
        <option value=3>Третий </option>
        <option value=4>Четвертый </option>
    </select>
</p>
```

Результат представлен на скриншоте ниже

![](./images/lab7-select-list.png)

- Управляющие поля

```html
<h2>Управляющие поля</h2>
<p>
    <form action="URL" method="post">
        <label for="firstname">Имя: </label>
        <input type="text" id="firstname"><br>

        <label for="lastname">Фамилия: </label>
        <input type="text" id="lastname"><br>

        <label for="email">e-mail: </label>
        <input type="text" id="email"><br>

        <input type="radio" name="sex" value="Мужской">Мужской<br>

        <input type="radio" name="sex" value="Женский">Женский<br>
        
        <input type="submit" value="Отправить"> <input type="reset">
    </form>
</p>
```

Результат представлен на скриншоте ниже

![](./images/lab7-fields.png)



#### Ответ на вопросы:

1. Что такое формы? Для чего они используются?
2. Какие элементы форм вы знаете? Как их создать?
3. Какие элементы форм чаще всего встречаются на сайтах (и на каких)?