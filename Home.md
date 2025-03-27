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

В функцию передается экземпляр [AccessibilityNodeInfo](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo), представляющий информацию о ноде поля ввода, на котором пользователь вызвал команду, а также объект запроса пользователя, который хранит текст и аргументы, позволяя сформировать ответ.

## Объект запроса
Позволяет выводить результат выполнения команды, а также хранит аргументы и текст поля ввода.

```lua
local function democmd(_, query)
    local args = query:getArgs() -- аргумент
    query:answer("Вызов команды с аргументом " .. args)
end

return function(module)
    module:registerCommand("demo", democmd)
end
```

### Методы объекта запроса
* ```query:getText()``` - Получить текущую строку поля ввода

* ```query:getExpression()``` - Получить строку выражения вызова команды

* ```query:getArgs()``` - Получить строку аргумента команды

* ```query:getAccessibilityNodeInfo()``` - Получить информацию о ноде поля ввода

* ```query:replaceExpression(string)``` - Возвращает текст поля ввода с замененным выражением вызова команды, что может быть полезно для получения текста за вызовом команды.

* ```query:answer(text = "")``` - Устанавливает текст в поле ввода заместо вызова команды

## Наблюдатель
Функция обратного вызова, вызываемая при совпадении с маской события, указанной при регистрации наблюдателя.

На вход получает экземпляр [AccessibilityNodeInfo](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo), представляющий информацию о ноде поля ввода, в котором произошло событие.
 
**Доступные типы событий:**

```inline.TYPE_TEXT_CHANGED``` - при изменении текста в поле ввода

```inline.TYPE_SELECTION_CHANGED``` - при изменении позиции курсора в поле ввода

```inline.TYPE_ALL_MASK``` - все события, перечисленные выше.

```lua
local function demo(input)
    inline:setText(input, "") -- недопустили ввод в поле ввода
end

return function(module)
    module:registerWatcher(demo, inline.TYPE_TEXT_CHANGED)
end
```

## Глобальный объект inline
Представляет собой экземпляр службы Android с набором вспомогательных функций для управления полями ввода и регистрации модулей.

Унаследован от [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService).

### Основные методы и поля inline
* ```inline:setText(node, text)``` - Устанавливает текст в переданной AccessibilityNodeInfo

* ```inline:setSelection(node, start, end)``` - Устанавливает позицию курсора в переданной AccessibilityNodeInfo

* ```inline:cut(node)``` - Вырезает текст в буфер обмена в переданной AccessibilityNodeInfo

* ```inline:copy(node)``` - Копирует текст в буфер обмена в переданной AccessibilityNodeInfo

* ```inline:paste(node)``` - Вставляет текст из буфера обмена в переданной AccessibilityNodeInfo

* ```inline:createEnvironment()``` - Создает Lua среду

* ```inline:isFloatingWindowSupported()``` - Возвращает булево значение, указывающее на поддержку плавающих окон.

* ```inline:showFloatingWindow(config, function)``` - Создает плавающее окно с указанной таблицей конфигурации и функции возвращающая предпочтения

* ```inline:loadModules()``` - Загружает модули 

* ```inline:getSharedPreferences(name)``` - Возвращает [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) по названию

* ```inline:toast(string)``` - Выводит сообщение на экран пользователю

* ```inline:timerTask(function)``` - Создает задачу таймера из функции, возвращает [java.util.TimerTask](https://developer.android.com/reference/java/util/TimerTask)

* ```inline:getTimer()``` - Возвращает [java.util.Timer](https://developer.android.com/reference/java/util/Timer)

* ```inline:getDefaultSharedPreferences()``` - Возвращает [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) по умолчанию

* ```inline:getAllCommands()``` - HashMap команд

* ```inline:getAllWatchers()``` - HashMap наблюдателей

* ```inline:getAllPreferences()``` - HashMap предпочтений

* ```inline:getAllCommandFinders()``` - HashSet поиска команд

## Методы модулей
* ```module:setCategory(name)``` - Указывает категорию, которая будет применяться к следующим регистрациям команд и предпочтений

* ```module:getCategory()``` - Получить текущее название категории

* ```module:getFilepath()``` - Получить путь к модулю

* ```module:registerCommand(name, function [, description])``` - Регистрирует новую команду

* ```module:registerWatcher(function, mask = inline.TYPE_TEXT_CHANGED)``` - Регистрирует новый наблюдатель для указанного типа событий

* ```module:registerCommandFinder(function)``` - Регистрирует поиск команд

* ```module:registerPreferences(sharedPreferences, function)``` - Регистрирует каталог предпочтений с указанными [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences)

* ```module:registerPreferences(function)``` - Регистрирует каталог предпочтений

* ```module:unregisterCommand(name)``` - Отменяет регистрацию команды по имени

* ```module:unregisterWatcher(function)``` - Отменяет регистрацию наблюдателя по функции

* ```module:unregisterCommandFinder(function)``` - Отменяет регистрацию поиска команд по функции

## Предпочтения пользователя
Меню предпочтений доступно через контекстное меню приложения и представляет собой списки по категориям, содержащие различные элементы интерфейса. Плавающие окна могут использовать те же элементы интерфейса, что и меню предпочтений.

```lua
local function getPreferences(builder)
    return {
        builder.checkBox("prefs_key1", "Example Checkbox 1"),
        builder.checkBox("prefs_key2", "Example Checkbox 2"):setDefault(true),
        builder.textInput("prefs_key3", "Enter Text Here")
    }
end

return function(module)
    module:registerPreferences(getPreferences)
end
```

### Методы `Builder` для диалога предпочтений

* ```builder:create(title, [sharedPreferences], builder...)``` - Создает новый диалог предпочтений

* ```builder:cancel()``` - Закрыть диалог предпочтений

## Плавающие окна
```lua
inline:showFloatingWindow({ noLimits = true }, function(ui)
    return {
        "Text",
        {
            ui.button("Info", function()
            end),
            ui.spacer(8),
            ui.button("Close", function()
               ui:close()
            end)
         }
    }
end)
```

### Настройки плавающего окна

* ```autoFocus = true``` - Автоматическая фокусировка на окне при нажатии на элементы ввода и разфокусировка при нажатии вне окна

* ```cornerRadius = 16``` - Закругление окна

* ```padding = {16, 16, 16, 16}``` - Отступ элементов в окне

* ```noLimits = false``` - Может ли окно выходить за пределы экрана

* ```transparent = false``` - Прозрачное окно

* ```backgroundColor -- по умолчанию в зависимости от темы``` - Цвет фона окна

* ```sharedPreferences -- по умолчанию``` - SharedPreferences

### Методы `Builder` для плавающего окна

* ```builder:close()``` - Закрыть окно

## Элементы интерфейса
Для создания предпочтений и пользовательского интерфейса, передается таблица `Builder`, предоставляющий методы для создания различных элементов интерфейса.

#### Button 
_Унаследован от [MaterialButton](https://developer.android.com/reference/com/google/android/material/button/MaterialButton)_

* ```builder.button(text, function)``` - Конструктор с слушателем

* ```builder.button(text)``` - Конструктор

* ```button:setListener(function)``` - Установить слушатель кнопки, возвращает себя

#### CheckBox 
_Унаследован от [MaterialCheckBox](https://developer.android.com/reference/com/google/android/material/checkbox/MaterialCheckBox)_

* ```builder.checkBox(sharedKey, text)``` - Конструктор

* ```builder.checkBox(text, function)``` - Конструктор с слушателем

* ```builder.checkBox(text)``` - Конструктор

* ```checkBox:setListener(function)``` - Установить слушатель, возвращает себя

* ```checkBox:setSharedKey(string)``` - Установить ключ предпочтения, возвращает себя

* ```checkBox:setDefault(boolean)``` - Установить значение по умолчанию, возвращает себя

#### SeekBar 
_Унаследован от [AppCompatSeekBar](https://developer.android.com/reference/androidx/appcompat/widget/AppCompatSeekBar)_

* ```builder.seekBar(sharedKey, max)``` - Конструктор с указанием максимального значения

* ```builder.seekBar(onStopTracking, max)``` - Конструктор с слушателем

* ```builder.seekBar(onStopTracking)``` - Конструктор с слушателем

* ```seekBar:setOnStopTracking(function)``` - Установить слушатель остановки перемещения ползунка, возвращает себя

* ```seekBar:setOnProgressChanged(function)``` - Установить слушатель изменения прогресса, возвращает себя

* ```seekBar:setSharedKey(string)``` - Установить ключ предпочтения, возвращает себя

* ```seekBar:setDefault(boolean)``` - Установить значение по умолчанию, возвращает себя

#### Spinner 
_Унаследован от [AppCompatSpinner](https://developer.android.com/reference/androidx/appcompat/widget/AppCompatSpinner)_

* ```builder.spinner(sharedKey, choices)``` - Конструктор с указанием ключа предпочтения и списка вариантов.

* ```builder.spinner(choices, listener)``` - Конструктор с указанием списка вариантов и слушателя.

* ```spinner:setListener(function)``` - Установить слушатель выбора, возвращает себя.

* ```spinner:setSharedKey(string)``` - Установить ключ предпочтения, возвращает себя.

#### Text
_Унаследован от [AppCompatTextView](https://developer.android.com/reference/androidx/appcompat/widget/AppCompatTextView)_

* ```builder.text(text)``` - Конструктор с указанием текста для отображения.

* ```"Text"``` - Возможно использование строки для создания элемента текста

#### TextInput
_Унаследован от [TextInputLayout](https://developer.android.com/reference/com/google/android/material/textfield/TextInputLayout)_

* ```builder.textInput(sharedKey, hint)``` - Конструктор с указанием ключа предпочтения и подсказки.

* ```builder.textInput(hint, listener)``` - Конструктор с указанием подсказки и слушателя.

* ```builder.textInput(hint)``` - Конструктор с указанием только подсказки.

* ```textInput:setListener(function)``` - Установить слушатель ввода, возвращает себя.

* ```textInput:setSharedKey(string)``` - Установить ключ предпочтения, возвращает себя.

* ```textInput:setDefault(string)``` - Установить значение по умолчанию, возвращает себя.

#### Column
_Унаследован от [LinearLayout](https://developer.android.com/reference/android/widget/LinearLayout)_

* ```builder.column(views)``` - Конструктор для создания вертикальной колонки, принимающий таблицу `views`, содержащую элементы интерфейса.

* ```{}``` - Создает колонку элементов, внутри строки элементов

#### Row
_Унаследован от [LinearLayout](https://developer.android.com/reference/android/widget/LinearLayout)_

* ```builder.row(views)``` - Конструктор для создания горизонтальной строки, принимающий таблицу `views`, содержащую элементы интерфейса.

* ```{}``` - Создает строку элементов, внутри колонки элементов

#### Spacer
Унаследован от [View](https://developer.android.com/reference/android/view/View)

* ```builder.spacer(padding)``` - Конструктор для создания элемента-прокладки с указанным значением отступа (padding).