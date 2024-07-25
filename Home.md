Welcome to the SKitLs.Data.InputForms wiki!

# Contents

- [Classes brief](#Classes-Brief)
  - [Form class](#The-Form-class)
  - [Data Attributes](#Data-Attributes)
  - [Input Parts](#Input-Parts)
  - [Fields Mapper](#Fields-Mapper)

# Classes brief

## The Form class

The form class (`InputForm` and `InputForm<T>`) is the starting point of your project. It allows you to wrap your user input data in a universal class, which will independently map the declared properties to [Input Fields](#Input-Parts) (`InputPartBase`).

Through this class can be configured: [fields mapper](#Fields-Mapper), form language or Localizer (see more about [localizations](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/wiki)). The form stores the original input data object `T`. It can apply the read changes to the original object using the `ApplyChanges()` method, if the input rules have not been violated.

Detailed information could be found [here](https://github.com/SKitLs-dev/SKitLs.Data.InputForms/wiki/Creating-forms).

_[Back to contents](#Contents)_

## Data Attributes

Forms are created based on a custom data class that declares the required properties. These properties are determined by attributes inherited from `InputDataBaseAttribute`. Guide by adding your own attributes and [field](#Input-Parts) type [here](https://github.com/SKitLs-dev/SKitLs.Data.InputForms/wiki/Customizing-Fields).

List of available attributes (v1.0.0):
- _abstract_ `InputDataBaseAttribute`
- `TextInputAttribute` - for text input
- `IntInputAttribute` - for number input (supports min and max values restrictions)
- `BoolDataAttribute` - for bool input (flags)
- `BrowseDataAttribute` - for files or directories select
- `SelectDataAttribute` - for selecting value from list of values

_[Back to contents](#Contents)_


## Input Parts

Properties declared in a data class are automatically converted into *input fields* (`InputPartBase` class) using the [fields mapper](#Fields-Mapper).

The field class contains the following properties:
- Parent form
- Information about the associated field
- Accessibility (`Locked`)
- Base meta attribute
- Entered value
- Input validation method
- Input validation flag
- Value builder method (usually most of the input is a string. This method automates the conversion strings to the target data type).

The input field class allows you to check the correctness of the input using `Preview()` methods.

_[Back to contents](#Contents)_

## Fields Mapper

To map a data attribute to an input field, a `FieldMapper` class is used. It stores a set of mapping rules. You can add your own input rules using the `DeclareInputField()` method. List of predefined mapping rules:

- BoolDataAttribute -> BoolInputPart
- TextInputAttribute -> StringInputPart
- IntInputAttribute -> StringInputPart
- SelectDataAttribute -> SelectInputPart
- BrowseDataAttribute -> BrowseInputPart

_[Back to contents](#Contents)_


# RU

В этом классе могут быть настроены: язык формы, локализатор, маппер. Форма хранит исходный объект данных ввода Т. Она может применить прочитанные изменения к исходному объекту посредством метода АЧ, в случае, если не были нарушены правила ввода

Объявленные в классе данных свойства автоматически с помощью маппера преобразуются в ПОЛЯ. Класс поля содержит следующие свойства: родительская форма, информация о связанном поле, доступность, базовый мета-атрибут, введённое значение, метод проверки корректности ввода, флаг корректности ввода, метод сборки значения (как правило, большая часть ввода - строка. Данный метод автоматизирует преобразование строки к целевому типу данных). Класс поля ввода позволяет проверить корректность ввода методами Превью.

Формы создаются на основе пользовательского класса данных, в котором объявления требуемые свойства. Данные свойства определяются аттрибутами, наследованными от Ч. Гад по добавлению собственных аттрибутов. Список доступных аттбритуов

Для сопоставления аттрибута данных с полем для ввода используется класс, который хранит набор правил маппинга. Вы можете добавить свои правила ввода с помощью метода. Список предустановленных правил маппинга: