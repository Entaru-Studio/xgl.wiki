# xgl.newBox()
## Синтаксис
`xgl.newBox(name, x, y, width, height, isFilled)` - создаёт прямоугольник определённого размера и на определённой позиции

**name** (обязателен) - object, имя объекта

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

**width** (обязателен) - number, ширина объекта

**height** (обязателен) - number, высота объекта

**isFilled** (обязателен) - boolean, заполнен ли будет объект

## Пример
``` lua
xgl.newBox("myObject", 1, 1, 10, 10, true)
```
# xgl.newText()
## Синтаксис
`xgl.newText(name, text, x, y, align)` - создаёт текст на определённой позиции с определённым выравниванием

**name** (обязателен) - object, имя объекта

**text** (обязателен) - string, содержимое текста

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

**align** (обязателен) - string, выравнивание текста. Может быть `left`, `center` или `right`

## Пример
``` lua
xgl.newText("myText", "Hello world", 2, 2, "left")
```
# xgl.newGroup()
## Синтаксис
`xgl.newGroup(name)` - создаёт группу

**name** (обязателен) - object, имя группы

## Пример

``` lua
xgl.newGroup("myGroup")
```
# xgl.newLine()
## Синтаксис
`xgl.newLine(name, startX, startY, endX, endY)` - создаёт линию, которая проходит с 1 точки в другую