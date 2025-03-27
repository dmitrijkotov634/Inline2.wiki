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

## Команды
Команды представляют собой функции, которые можно вызвать по названию, передав необходимый аргумент в виде строки. Команды могут быть сгруппированы по категориям и содержать описание, что позволяет получать список доступных команд с помощью команды `{help}$`.

В функцию передается экземпляр [AccessibilityNodeInfo](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo), представляющий ноду поля ввода, на котором пользователь вызвал команду, а также объект запроса пользователя, который хранит текст и аргументы, позволяя сформировать ответ.

## Объект запроса
Позволяет выводить результат выполнения команды, а также хранит аргументы и текст поля ввода.

```lua
local function democmd(_, query)
    local args = query:getArgs() -- аргумент
    query:answer("Вызов команды с аргументом " .. args)
end
```

### Функции объекта запроса
```query:getText()``` - Получить текущую строку поля ввода

```query:getExpression()``` - Получить строку выражения вызова команды

```query:getArgs()``` - Получить строку аргумента команды

```query:getAccessibilityNodeInfo()``` - Получить информацию о ноде поля ввода

```query:replaceExpression(string)``` - Возвращает текст поля ввода с замененным выражением вызова команды, что может быть полезно для получения текста за вызовом команды.

```query:answer(text = "")``` - Устанавливает текст в поле ввода заместо вызова команды

# Функции модулей
```module:setCategory(name)``` - Указывает категорию, которая будет применяться к следующим регистрациям команд и предпочтений

```module:getCategory()``` - Получить текущее название категории

```module:getFilepath()``` - Получить путь к модулю

```module:registerCommand(name, function [, description])``` - Регистрирует новую команду

```module:registerWatcher(function, mask = inline.TYPE_TEXT_CHANGED)``` - Регистрирует новый наблюдатель для указанного типа событий

```module:registerCommandFinder(function)``` - Регистрирует поиск команд

```module:registerPreferences(sharedPreferences, function)``` - Регистрирует каталог предпочтений с указанными sharedPreferences

```module:registerPreferences(function)``` - Регистрирует каталог предпочтений

```module:unregisterCommand(name)``` - Отменяет регистрацию команды по имени

```module:unregisterWatcher(function)``` - Отменяет регистрацию наблюдателя по функции

```module:unregisterCommandFinder(function)``` - Отменяет регистрацию поиска команд по функции

