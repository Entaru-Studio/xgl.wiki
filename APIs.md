# xgl.newBox()
## Синтаксис
`xgl.newBox(name, x, y, width, height, isFilled)` - создаёт прямоугольник определённого размера и на определённой позиции

**name** (обязателен) - string/number, имя объекта

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

**width** (обязателен) - number, ширина объекта

**height** (обязателен) - number, высота объекта

**isFilled** (обязателен) - boolean, заполнен ли будет объект

## Пример

```lua
xgl.newBox("myObject", 1, 1, 10, 10, true)
```

# xgl.newText()
## Синтаксис
`xgl.newText(name, text, x, y, align)` - создаёт текст на определённой позиции с определённым выравниванием

**name** (обязателен) - string/number, имя объекта

**text** (обязателен) - string/number, содержимое текста

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

**align** (обязателен) - string, выравнивание текста. Может быть `left`, `center` или `right`

## Пример

```lua
xgl.newText("myText", "Hello world", 2, 2, "left")
```

# xgl.newGroup()
## Синтаксис
`xgl.newGroup(name)` - создаёт группу

**name** (обязателен) - string/number, имя группы

## Пример

```lua
xgl.newGroup("myGroup")
```

# xgl.newLine()
## Синтаксис
`xgl.newLine(name, startX, startY, endX, endY)` - создаёт линию, которая проходит с одной точки в другую

**name** (обязателен) - string/number, имя объекта

**startX** (обязателен) - number, позиция первой точки по X

**startY** (обязателен) - number, позиция первой точки по Y

**endX** (обязателен) - number, позиция второй точки по X

**endY** (обязателен) - number, позиция второй точки по Y

## Пример

```lua
xgl.newLine("myLine", 1, 1, 51, 19)
```

# xgl.newImageNfp()
## Синтаксис
`xgl.newImageNfp(name, image, x, y)` - создаёт изображение в формате NFP на определённой позиции

**name** (обязателен) - string/number, имя объекта

**image** (обязателен) - table, изображение в формате NFP (см. `paintutils.loadImage`)

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

## Пример

```lua
local image = paintutils.loadImage("myImage.nfp")
xgl.newImageNfp("myImage", image, 1, 1)
```

# xgl.newImageXit()
## Синтаксис
`xgl.newImageXit(name, image, x, y, width, height)` - создаёт изображение в формате XIT на определённой позиции, при необходимости с масштабированием

**name** (обязателен) - string/number, имя объекта

**image** (обязателен) - table, изображение в формате XIT (см. `xgl.loadImage`)

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

**width** (необязателен) - number, ширина, до которой нужно масштабировать изображение. Если не указана — используется исходная ширина

**height** (необязателен) - number, высота, до которой нужно масштабировать изображение. Если не указана — используется исходная высота

## Пример

```lua
local image = xgl.loadImage("myImage.xit")
xgl.newImageXit("myImage", image, 1, 1)
```

```lua
local image = xgl.loadImage("myImage.xit")
xgl.newImageXit("myImage", image, 1, 1, 20, 10)
```

# xgl.newPixel()
## Синтаксис
`xgl.newPixel(name, x, y, color)` - создаёт пиксель на определённой позиции

**name** (обязателен) - string/number, имя объекта

**x** (обязателен) - number, позиция объекта по X

**y** (обязателен) - number, позиция объекта по Y

**color** (необязателен) - number, цвет пикселя (используйте `colors.` или `colours.`). По умолчанию `colors.white`

## Пример

```lua
xgl.newPixel("myPixel", 5, 5, colors.red)
```

# xgl.loadImage()
## Синтаксис
`xgl.loadImage(path)` - загружает изображение из файла в формате JSON (XIT) и возвращает его данные

**path** (обязателен) - string, путь к файлу изображения

## Возвращает
`table` - данные изображения в формате XIT (поля `image`, `width`, `height`)

## Пример

```lua
local image = xgl.loadImage("myImage.xit")
```

# xgl.setImage()
## Синтаксис
`xgl.setImage(name, image)` - изменяет изображение объекта типа `imageNfp` или `imageXit`

**name** (обязателен) - string/number, имя объекта

**image** (обязателен) - table, новое изображение

## Пример

```lua
local image = xgl.loadImage("anotherImage.xit")
xgl.setImage("myImage", image)
```

# xgl.setLinePoses()
## Синтаксис
`xgl.setLinePoses(name, startX, startY, endX, endY)` - изменяет позиции начала и конца линии

**name** (обязателен) - string/number, имя объекта

**startX** (обязателен) - number, новая позиция первой точки по X

**startY** (обязателен) - number, новая позиция первой точки по Y

**endX** (обязателен) - number, новая позиция второй точки по X

**endY** (обязателен) - number, новая позиция второй точки по Y

## Пример

```lua
xgl.setLinePoses("myLine", 2, 2, 40, 15)
```

# xgl.insert()
## Синтаксис
`xgl.insert(name, object)` - помещает объект в группу

**name** (обязателен) - string/number, имя группы

**object** (обязателен) - string/number, имя объекта, который нужно поместить в группу

## Пример

```lua
xgl.insert("myGroup", "myObject")
```

# xgl.extract()
## Синтаксис
`xgl.extract(object)` - извлекает объект из группы (возвращает в корень)

**object** (обязателен) - string/number, имя объекта, который нужно извлечь из группы

## Пример

```lua
xgl.extract("myObject")
```

# xgl.setColor()
## Синтаксис
`xgl.setColor(name, color)` - изменяет цвет объекта

**name** (обязателен) - string/number, имя объекта

**color** (обязателен) - number, новый цвет объекта (используйте `colors.` или `colours.`)

## Пример

```lua
xgl.setColor("myObject", colors.red)
```

# xgl.setBackgroundColor()
## Синтаксис
`xgl.setBackgroundColor(name, color)` - изменяет цвет фона текста

**name** (обязателен) - string/number, имя объекта

**color** (обязателен) - number, новый цвет фона (используйте `colors.` или `colours.`)

## Пример

```lua
xgl.setBackgroundColor("myText", colors.blue)
```

# xgl.getColor()
## Синтаксис
`xgl.getColor(name)` - возвращает текущий цвет объекта

**name** (обязателен) - string/number, имя объекта

## Возвращает
`number` - цвет объекта

## Пример

```lua
local color = xgl.getColor("myObject")
```

# xgl.getBackgroundColor()
## Синтаксис
`xgl.getBackgroundColor(name)` - возвращает текущий цвет фона текста

**name** (обязателен) - string/number, имя объекта

## Возвращает
`number` - цвет фона объекта

## Пример

```lua
local bgColor = xgl.getBackgroundColor("myText")
```

# xgl.setPos()
## Синтаксис
`xgl.setPos(name, x, y)` - изменяет позицию объекта

**name** (обязателен) - string/number, имя объекта

**x** (обязателен) - number, новая позиция объекта по X

**y** (обязателен) - number, новая позиция объекта по Y

## Пример

```lua
xgl.setPos("myObject", 5, 5)
```

# xgl.getPos()
## Синтаксис
`xgl.getPos(name)` - возвращает текущую позицию объекта

**name** (обязателен) - string/number, имя объекта

## Возвращает
`number, number` - позиция объекта по X и по Y

## Пример

```lua
local x, y = xgl.getPos("myObject")
```

# xgl.setWidth()
## Синтаксис
`xgl.setWidth(name, width)` - изменяет ширину объекта

**name** (обязателен) - string/number, имя объекта

**width** (обязателен) - number, новая ширина объекта

## Пример

```lua
xgl.setWidth("myObject", 20)
```

# xgl.setHeight()
## Синтаксис
`xgl.setHeight(name, height)` - изменяет высоту объекта

**name** (обязателен) - string/number, имя объекта

**height** (обязателен) - number, новая высота объекта

## Пример

```lua
xgl.setHeight("myObject", 20)
```

# xgl.getWidth()
## Синтаксис
`xgl.getWidth(name)` - возвращает текущую ширину объекта

**name** (обязателен) - string/number, имя объекта

## Возвращает
`number` - ширина объекта

## Пример

```lua
local width = xgl.getWidth("myObject")
```

# xgl.getHeight()
## Синтаксис
`xgl.getHeight(name)` - возвращает текущую высоту объекта

**name** (обязателен) - string/number, имя объекта

## Возвращает
`number` - высота объекта

## Пример

```lua
local height = xgl.getHeight("myObject")
```

# xgl.setSize()
## Синтаксис
`xgl.setSize(name, width, height)` - изменяет ширину и высоту объекта

**name** (обязателен) - string/number, имя объекта

**width** (обязателен) - number, новая ширина объекта

**height** (обязателен) - number, новая высота объекта

## Пример

```lua
xgl.setSize("myObject", 20, 20)
```

# xgl.getSize()
## Синтаксис
`xgl.getSize(name)` - возвращает текущие ширину и высоту объекта

**name** (обязателен) - string/number, имя объекта

## Возвращает
`number, number` - ширина и высота объекта

## Пример

```lua
local width, height = xgl.getSize("myObject")
```

# xgl.setText()
## Синтаксис
`xgl.setText(name, text)` - изменяет содержимое текста

**name** (обязателен) - string/number, имя объекта

**text** (обязателен) - string/number, новое содержимое текста

## Пример

```lua
xgl.setText("myText", "New text")
```

# xgl.rename()
## Синтаксис
`xgl.rename(oldName, newName)` - переименовывает объект

**oldName** (обязателен) - string/number, текущее имя объекта

**newName** (обязателен) - string/number, новое имя объекта

## Пример

```lua
xgl.rename("myObject", "myNewObject")
```

# xgl.remove()
## Синтаксис
`xgl.remove(name)` - удаляет объект

**name** (обязателен) - string/number, имя объекта

## Пример

```lua
xgl.remove("myObject")
```

# xgl.setVisibility()
## Синтаксис
`xgl.setVisibility(name, state)` - изменяет видимость объекта

**name** (обязателен) - string/number, имя объекта

**state** (обязателен) - boolean, новая видимость объекта

## Пример

```lua
xgl.setVisibility("myObject", false)
```

# xgl.isExists()
## Синтаксис
`xgl.isExists(name)` - проверяет, существует ли объект

**name** (обязателен) - string/number, имя объекта

## Возвращает
`boolean` - существует ли объект

## Пример

```lua
if xgl.isExists("myObject") then
    print("Object exists")
end
```

# xgl.draw()
## Синтаксис
`xgl.draw()` - отрисовывает все видимые объекты на экране

## Пример

```lua
xgl.draw()
```

# xgl.ver()
## Синтаксис
`xgl.ver()` - возвращает версию библиотеки

## Возвращает
`number, string, string` - мажорная версия, версия в виде строки, информация об авторских правах

## Пример

```lua
local major, version, copyright = xgl.ver()
print(version) -- "1.2"
```