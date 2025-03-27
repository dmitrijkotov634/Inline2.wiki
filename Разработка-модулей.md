# Модули
Inline имеет модульную архитектуру, позволяющую добавлять уникальные функции в приложение.

Каждый модуль представляет собой Lua-файл, совместимый с Lua 5.2. Инициализация модуля осуществляется через функцию, которая возвращается из этого файла.

## Hello world!
```lua
local function hellocmd(_, query)
    query:answer("Hello, world!")
end

return function(module)
    module:registerCommand("hello", hellocmd, "Prints hello world")
end
```