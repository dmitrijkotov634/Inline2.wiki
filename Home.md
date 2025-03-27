# Введение
**Inline** — это фреймворк на базе службы специальных возможностей Android (Accessibility Service), позволяющий расширять и автоматизировать взаимодействие с полями ввода текста. С помощью модулей, написанных на Lua (совместимых с Lua 5.2), вы можете добавлять пользовательские команды, автоматизировать ввод, создавать пользовательские интерфейсы и многое другое.

# Модули
Каждый модуль представляет собой отдельный Lua-файл (.lua), расположенный в директории модулей Inline `/sdcard/inline` или во внутренней директории приложения.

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
* ```query:getText() -> string``` - Получить текущую строку поля ввода

* ```query:getExpression() -> string``` - Получить строку выражения вызова команды

* ```query:getArgs() -> string``` - Получить строку аргумента команды

* ```query:getAccessibilityNodeInfo() -> AccessibilityNodeInfo``` - Получить информацию о ноде поля ввода

* ```query:replaceExpression(string) -> string``` - Возвращает полную исходную строку поля ввода, где выражение вызова команды (expression) заменено на replacementText. **Важно:** Этот метод не изменяет поле ввода сам по себе, он лишь возвращает измененную строку.

* ```query:answer(text = "")``` - Устанавливает текст в поле ввода заместо вызова команды

## Наблюдатель
Функция обратного вызова, вызываемая при совпадении с маской события, указанной при регистрации наблюдателя.

На вход получает экземпляр [AccessibilityNodeInfo](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo), представляющий информацию о ноде поля ввода, в котором произошло событие.
 
**Доступные типы событий:**

```inline.TYPE_TEXT_CHANGED``` - при изменении текста в поле ввода

```inline.TYPE_SELECTION_CHANGED``` - при изменении позиции курсора в поле ввода

```inline.TYPE_ALL_MASK``` - все события, перечисленные выше.

```lua
-- Пример: Логирование изменений текста
local function logger(input)
    local text = input:getText()
    if text ~= nil and text.toString ~= nil then
        text = text:toString()
        inline:toast("Текст изменен в поле: " .. text)
    end
end

return function(module)
   -- Регистрируем наблюдатель только для изменений текста
    module:registerWatcher(logger, inline.TYPE_TEXT_CHANGED)
end
```

## Глобальный объект inline
Представляет собой экземпляр службы `AccessibilityService` и предоставляет доступ к функциям **Android API** и управлению полями ввода. Доступен глобально во всех ваших Lua-скриптах.

### Основные методы и поля inline
* ```inline:setText(node, text)``` - Устанавливает текст в переданной AccessibilityNodeInfo

* ```inline:setSelection(node, start, end)``` - Устанавливает позицию курсора в переданной AccessibilityNodeInfo

* ```inline:cut(node)``` - Вырезает текст в буфер обмена в переданной AccessibilityNodeInfo

* ```inline:copy(node)``` - Копирует текст в буфер обмена в переданной AccessibilityNodeInfo

* ```inline:paste(node)``` - Вставляет текст из буфера обмена в переданной AccessibilityNodeInfo

* ```inline:isFloatingWindowSupported() -> boolean``` - Возвращает булево значение, указывающее на поддержку плавающих окон.

* ```inline:showFloatingWindow(config, builderFunction) -> FloatingWindow``` - Создает плавающее окно с указанной таблицей конфигурации и функции возвращающая предпочтения

* ```inline:getSharedPreferences(name)``` - Возвращает [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) по названию

* ```inline:toast(string)``` - Выводит сообщение на экран пользователю

* ```inline:timerTask(function)``` - Создает объект [java.util.TimerTask](https://developer.android.com/reference/java/util/TimerTask) из Lua-функции

* ```inline:getTimer() -> Timer``` - Возвращает [java.util.Timer](https://developer.android.com/reference/java/util/Timer) для планирования задач `TimerTask`

* ```inline:getDefaultSharedPreferences()``` - Возвращает [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) по умолчанию

## Методы модулей
* ```module:setCategory(name)``` - Указывает категорию, которая будет применяться к следующим регистрациям команд и предпочтений

* ```module:getCategory() -> string``` - Получить текущее название категории

* ```module:getFilepath() -> string``` - Получить путь к модулю

* ```module:registerCommand(name, function [, description])``` - Регистрирует новую команду (см. раздел "Команды")

* ```module:registerWatcher(function, mask = inline.TYPE_TEXT_CHANGED)``` - Регистрирует новый наблюдатель для указанного типа событий (см. раздел "Наблюдатели")

* ```module:registerCommandFinder(function)``` - Регистрирует поиск команд

* ```module:registerPreferences(sharedPreferences, function)``` - Регистрирует каталог предпочтений с указанными [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences)

* ```module:registerPreferences(function)``` - Регистрирует каталог предпочтений

* ```module:unregisterCommand(name)``` - Отменяет регистрацию команды по имени. Полезно для динамического управления командами модуля

* ```module:unregisterWatcher(function)``` - Отменяет регистрацию наблюдателя (требуется ссылка на ту же функцию, что была передана при регистрации)

* ```module:unregisterCommandFinder(function)``` - Отменяет регистрацию поиска команд по функции

## Предпочтения пользователя
Inline позволяет создавать два типа UI: страницы настроек (Предпочтения) и Плавающие окна. Оба используют один и тот же набор элементов интерфейса, создаваемых через таблицу-строитель.

```lua
local function getPreferences(builder)
    return {
        builder:checkBox("my_module_enabled", "Включить фичу X"):setDefault(true),
        builder:textInput("user_api_key", "API Ключ пользователя"),
        builder:seekBar("update_interval", 100):setDefault(30) -- Пример с SeekBar
    }
end

return function(module)
    module:setCategory("Мой Супер Модуль")
    module:registerPreferences(getPreferences)
     -- Пример чтения настройки в команде
    module:registerCommand("doFeatureX", function(_, query)
        local currentPrefs = inline:getSharedPreferences(PREFS_NAME)
        local isEnabled = currentPrefs:getBoolean("my_module_enabled", true) -- Читаем значение
        if isEnabled then
            local apiKey = currentPrefs:getString("user_api_key", "")
            query:answer("Фича X включена! API Ключ: " .. apiKey)
        else
            query:answer("Фича X отключена в настройках.")
        end
    end, "Выполнить фичу X, если включена")
end
```

### Методы для диалога предпочтений

* ```builder:create(title, [sharedPreferences], builder...)``` - Создает новый диалог предпочтений

* ```builder:cancel()``` - Закрыть текущий диалог предпочтений

## Плавающие окна
Позволяют отображать кастомный UI поверх других приложений. Используются для интерактивных инструментов, панелей быстрого доступа и т.д.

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

* ```autoFocus = true``` - Автофокус на элементах ввода в окне, разфокусировка при клике вне окна

* ```cornerRadius = 16``` - Радиус скругления углов окна (в dp)

* ```padding = {left, top, right, bottom}``` - Внутренние отступы окна (в dp)

* ```noLimits = false``` - Может ли окно выходить за пределы экрана

* ```transparent = false``` - Прозрачное окно

* ```backgroundColor = colorInt-- по умолчанию в зависимости от темы``` - Цвет фона окна

* ```sharedPreferences = prefs``` - Объект SharedPreferences для элементов окна (по умолчанию - default shared prefs)

### Методы для плавающего окна
_Внутри builderFunction плавающего окна_

* ```ui:close()``` - Закрыть окно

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

* ```"Text"``` - Строка в Lua также интерпретируется как текстовый элемент 

#### TextInput
_Унаследован от [TextInputLayout](https://developer.android.com/reference/com/google/android/material/textfield/TextInputLayout)_

* ```builder.textInput(sharedKey, hint)``` - Конструктор с указанием ключа предпочтения и подсказки.

* ```builder.textInput(hint, listener)``` - Конструктор с указанием подсказки и слушателя.

* ```builder.textInput(hint)``` - Конструктор с указанием только подсказки.

* ```textInput:setListener(function)``` - Установить слушатель ввода, возвращает себя.

* ```textInput:setSharedKey(string)``` - Установить ключ предпочтения, возвращает себя.

* ```textInput:setDefault(string)``` - Установить значение по умолчанию, возвращает себя.

#### Column (Вертикальное расположение)
_Унаследован от [LinearLayout](https://developer.android.com/reference/android/widget/LinearLayout)_

* ```builder.column(views)``` - Конструктор для создания вертикальной колонки, принимающий таблицу `views`, содержащую элементы интерфейса.

* ```{}``` (внутри Row или по умолчанию) - Создает колонку элементов, внутри строки элементов

#### Row (Горизонтальное расположение)
_Унаследован от [LinearLayout](https://developer.android.com/reference/android/widget/LinearLayout)_

* ```builder.row(views)``` - Конструктор для создания горизонтальной строки, принимающий таблицу `views`, содержащую элементы интерфейса.

* ```{}``` (внутри Column) - Создает строку элементов, внутри колонки элементов

#### Spacer (Разделитель/Отступ)
Унаследован от [View](https://developer.android.com/reference/android/view/View)

* ```builder.spacer(padding)``` - Конструктор для создания элемента-прокладки с указанным значением отступа (padding).

## Встроенные библиотеки

Импорт происходит с помощью функции `require`.

### colorama
Инструмент для форматирования текста с использованием HTML-подобных тегов.

**Константы**

*   

**Функции**

*   `colorama.init(context [, availability]) -> nil` - Инициализирует библиотеку для указанного контекста.
*   `colorama.wrap(command) -> function` - Оборачивает функцию команды для поддержки форматированного вывода через `coloramaQuery`.
*   `colorama.of(query) -> userdata` - Возвращает специальный объект `coloramaQuery` для форматированного ответа.
*   `colorama.quote(text) -> string` - Экранирует специальные HTML символы в тексте.
*   `colorama.font(text, color) -> string` - Оборачивает текст в тег `<font color="...">`.
*   `colorama.text(sep, text...) -> string` - Объединяет строки `text` через разделитель `sep`.
*   `colorama.bold(text) -> string` - Оборачивает текст в тег `<b>`.
*   `colorama.italic(text) -> string` - Оборачивает текст в тег `<i>`.
*   `colorama.small(text) -> string` - Оборачивает текст в тег `<small>`.
*   `colorama.big(text) -> string` - Оборачивает текст в тег `<big>`.
*   `colorama.strike(text) -> string` - Оборачивает текст в тег `<strike>`.
*   `colorama.subscript(text) -> string` - Оборачивает текст в тег `<sub>`.
*   `colorama.h1(text) -> string` - Оборачивает текст в тег `<h1>`.
*   `colorama.h2(text) -> string` - Оборачивает текст в тег `<h2>`.
*   `colorama.h3(text) -> string` - Оборачивает текст в тег `<h3>`.
*   `colorama.h4(text) -> string` - Оборачивает текст в тег `<h4>`.
*   `colorama.h5(text) -> string` - Оборачивает текст в тег `<h5>`.
*   `colorama.h6(text) -> string` - Оборачивает текст в тег `<h6>`.

## http
*(com.wavecat.inline.libs.http)*

Библиотека для выполнения HTTP-запросов с использованием OkHttp3.

```lua
local http = require("com.wavecat.inline.libs.http")
```

**Константы**

*   `http.Request` (`userdata`) - Класс `okhttp3.Request` для создания запросов.

**Функции**

*   `http.buildUrl(url, params) -> userdata` - Строит объект `okhttp3.HttpUrl` из базового URL и таблицы GET-параметров.
*   `http.buildFormBody(data) -> userdata` - Строит тело запроса `okhttp3.FormBody` из таблицы данных формы.
*   `http.buildMultipartBody(data) -> userdata` - Строит составное тело запроса `okhttp3.MultipartBody` из таблицы частей.
*   `http.buildBody(data, mediaType) -> userdata` - Строит тело запроса `okhttp3.RequestBody` из строки и медиа-типа.
*   `http.buildHeaders(table) -> userdata` - Строит объект `okhttp3.Headers` из таблицы заголовков.
*   `http.call(request [, onResponse [, onFailure ] ]) -> nil` - Выполняет HTTP запрос асинхронно, вызывая колбэки `onResponse(call, response)` или `onFailure(call, exception)`.

## utils
*(com.wavecat.inline.libs.utils)*

Набор вспомогательных утилит.

```lua
local utils = require("com.wavecat.inline.libs.utils")
```

**Функции**

*   `utils.split(string, regex [, limit ]) -> table` - Разделяет строку `string` по регулярному выражению `regex` на массив строк (не более `limit` частей).
*   `utils.escape(string) -> string` - Экранирует символы в строке, имеющие специальное значение в паттернах Lua.
*   `utils.parseArgs(string) -> table` - Разбирает строку на массив аргументов, используя правила, схожие с Unix shell (учитывает кавычки).

## utf8
*(com.wavecat.inline.libs.utf8)*

Функции для корректной работы со строками в кодировке UTF-8.

```lua
local utf8 = require("com.wavecat.inline.libs.utf8")
```

**Константы**

*   `utf8.charpattern` (`string`) - Паттерн Lua, соответствующий одному символу UTF-8.

**Функции**

*   `utf8.len(string) -> number` - Возвращает количество символов (code points) в строке UTF-8.
*   `utf8.sub(string, start [, end]) -> string` - Возвращает подстроку строки UTF-8, используя индексы символов (`start`, `end`), а не байт.

---