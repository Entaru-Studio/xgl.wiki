С версии 1.2 XGL начала поддерживать создание собственных плагинов для библиотеки

# Основные функции
## xgl.newCustomElement
### Синтаксис
`xgl.newCustomElement(typeName, renderFunction, createFunction)` - регистрирует новый тип объекта

**typeName** (обязателен) - string, тип нового объекта
**renderFunction** (обязателен) - function, функция, которая рисует новый объект
**createFunction** (обязателен) - function, функция, которая должна вернуть характеристики нового объекта

### Пример
``` lua
xgl.newCustomElement(
    "square",
    function(v)
        paintutils.drawPixel(v.x, v.y, v.color)
        paintutils.drawPixel(v.x+1, v.y, v.color)
        paintutils.drawPixel(v.x, v.y+1, v.color)
        paintutils.drawPixel(v.x+1, v.y+1, v.color)
    end,
    function(name, x, y)
        return {
            x = x,
            y = y,
            color = colors.white
        }
    end
)
```

## xgl.createCustom
### Синтаксис
`xgl.createCustom(typeName, name, args...)` - сама функция создания объекта
**typeName** (обязателен) - string, тип объекта
**name** (обязателен) - string/number, название объекта
**args...** (необязателен) - аргументы для создания объекта

### Пример
``` lua
-- Plugin
xgl.newCustomElement(
    "square",
    function(v)
        paintutils.drawPixel(v.x, v.y, v.color)
        paintutils.drawPixel(v.x+1, v.y, v.color)
        paintutils.drawPixel(v.x, v.y+1, v.color)
        paintutils.drawPixel(v.x+1, v.y+1, v.color)
    end,
    function(name, x, y)
        return {
            x = x,
            y = y,
            color = colors.white
        }
    end
)
-- Main code
local xgl = require "xgl"
local myPlugin = require "myPlugin"

xgl.createCustom("square", "mySquare", 2, 2)
xgl.draw()
```
### Примечание
Для удобства вы можете обернуть эту функцию в функцию из xgl, например:
``` lua
function xgl.newSquare(name, x, y)
    xgl.createCustom("square", name, x, y)
end
```
# Пример
``` lua
local xgl = require "xgl"

xgl.newCustomElement(
    "square",
    function(v)
        paintutils.drawPixel(v.x, v.y, v.color)
        paintutils.drawPixel(v.x+1, v.y, v.color)
        paintutils.drawPixel(v.x, v.y+1, v.color)
        paintutils.drawPixel(v.x+1, v.y+1, v.color)
    end,
    function(name, x, y)
        return {
            x = x,
            y = y,
            color = colors.white
        }
    end
)

function xgl.newSquare(name, x, y)
    xgl.createCustom("square", name, x, y)
end
```