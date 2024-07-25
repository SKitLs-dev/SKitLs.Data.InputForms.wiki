# Contents

- How to create a form and implement input through the console window [link](#Simple-form-Console-IO)
- Error localization: displaying an error message in the user's language [link](#Errors-Localization)
- Interface localization: title and description in the user's language [link](#View-Localization)
- Subscribe to input update: setting up dependencies [link](#Dependents)


# Simple form, Console IO

In this example, we will create a simple `MyDataForm` user input form that defines 3 types of data:
* User Name (string input)
* User Age (a number limited from 18 to 99)
* User Profession (select from a list).

Let's assign default data to the fields to make the example clearer.

```C#
public enum Profession
{
    Unknown, Doctor, Fireman, Programmer
}

public class MyFormData
{
    [TextInput("Name", "Enter your name")]
    public string Name { get; set; } = "None";

    [IntInput("Age", "Enter your age", 18, 99)]
    public int Age { get; set; } = 18;

    [SelectData("Profession", "Select your profession (d - doctor, f - fireman, p - programmer)", nameof(GetProfessions))]
    public Profession Profession { get; set; } = Profession.Unknown;

    public List<SelectValue> GetProfessions() => [ new("d", Profession.Doctor), new("f", Profession.Fireman), new("p", Profession.Programmer) ];

    public override string ToString() => $"Name: {Name}\nAge: {Age}\nProfession: {Profession}";
}
```

Now if we create a form based on `MyFormData` and look at its properties, we will see that they are identical to the properties of the form data class.

```C#
internal class Program
{
    public static InputForm<MyFormData> InputForm { get; set; } = new InputForm<MyFormData>(new());

    static void Main(string[] args)
    {
        InputForm = new InputForm<MyFormData>(new());

        Console.WriteLine($"The input form fields:\n{string.Join("\n", InputForm.GetDefinedParts().Select(x => $"- {x.InputCaption}: {x.GetInputValue()}"))}\n");
        Console.WriteLine($"The form data fields:\n{InputForm.FormData}");

        // Rest code...
    }
}
```

![DataForm-Output](https://github.com/user-attachments/assets/d22286c7-31fd-4a43-b264-6d441b748934)

To organize input-output, we realize a cycle through the input fields of our form.

The input requested from the user is validated using the `LocalSet Preview()` field method. This method returns information about violation of input restrictions: if the rules were violated, then we display error information. If the rules meet the specified requirements, then we assign the specified value to the variable.

```C#
foreach (var field in InputForm.GetDefinedParts())
{
    var ok = false;
    while (!ok)
    {
        Console.WriteLine(field.InputCaption);
        Console.Write(field.InputDescription + ": ");
        var value = Console.ReadLine();
        var error = field.Preview(value);
        if (error is not null)
        {
            Console.WriteLine(error.Value.LocalizationKey);
        }
        else
        {
            field.InputValue = value;
            ok = true;
        }
    }
}
```

In this case, the I/O in the console will look like this.

![Input-Example](https://github.com/user-attachments/assets/b14c58c4-f93f-4435-93fc-0dbe4f3be645)

[Localizing Error Messages](#Localizing-Form)

Please note that after directly entering data, only the fields of the input form are updated, while the original data remains unchanged.

This restriction is necessary in order not to violate the integrity of the original data in the process of entering new data. To update the original data, call the `T ApplyChanges()` method, which will return you the original class with the updated data. After that, it can be saved or passed further into the code.

```C#
Console.WriteLine("T ApplyChanges()");
var updatedData = InputForm.ApplyChanges();
Console.WriteLine($"The form data fields:\n{InputForm.FormData}");
Console.WriteLine($"The form data fields:\n{updatedData}");
// example: updatedData.Save()
```

![ApplyChanges-Example](https://github.com/user-attachments/assets/7fcd88ed-fbf7-4cc9-840e-cfba01219460)

The whole code:

```C#
internal class Program
{
    public static InputForm<MyFormData> InputForm { get; set; } = new InputForm<MyFormData>(new());

    static void Main(string[] args)
    {
        InputForm = new InputForm<MyFormData>(new());

        Console.WriteLine($"The input form fields:\n{string.Join("\n", InputForm.GetDefinedParts().Select(x => $"- {x.InputCaption}: {x.GetInputValue()}"))}\n");
        Console.WriteLine($"The form data fields:\n{InputForm.FormData}");
        Console.WriteLine();

        foreach (var field in InputForm.GetDefinedParts())
        {
            var ok = false;
            while (!ok)
            {
                Console.WriteLine(field.InputCaption);
                Console.Write(field.InputDescription + ": ");
                var value = Console.ReadLine();
                var error = field.Preview(value);
                if (error is not null)
                {
                    Console.WriteLine(error.Value.LocalizationKey);
                }
                else
                {
                    field.InputValue = value;
                    ok = true;
                }
            }
        }

        Console.WriteLine();
        Console.WriteLine($"The input form fields:\n{string.Join("\n", InputForm.GetDefinedParts().Select(x => $"- {x.InputCaption}: {x.GetInputValue()}"))}\n");
        Console.WriteLine($"The form data fields:\n{InputForm.FormData}");
        Console.WriteLine();

        Console.WriteLine("T ApplyChanges()");
        var updatedData = InputForm.ApplyChanges();
        Console.WriteLine($"The form data fields:\n{InputForm.FormData}");
        Console.WriteLine($"The form data fields:\n{updatedData}");
        // example: updatedData.Save()
    }
}
```

_[Back to contents](#Contents)_


# Localizing Form

## Errors Localization

Forms support localization (via [SKitLs.Utils.Localizations](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations)). The first and easiest localization to use is error message localization. To use localization capabilities, pass `ILocalizator` when creating a form, or set a static `DefaultLocalizator` property - it will automatically be applied to all created forms.

By default, when installing a package, the `Resource/Locals` folder should be created, which will contain localization files. You need to update the "Copy to Output Directory" property to `True` to include the required localizations in the final project. In addition, you can download the [localization source files](https://github.com/SKitLs-dev/SKitLs.Data.InputForms/tree/master/Resources/Locals) yourself if you need more fine-tuning and the ability to edit the files.

```C#
var localizator = new StoredLocalizator("Resources/Locals");

MyInputForm = new InputForm<MyFormData>(new(), localizator: localizator, language: LanguageCode.EN);

// OR

InputForm.DefaultLocalizator = localizator;
InputForm.DefaultLanguage = LanguageCode.EN;
MyInputForm = new InputForm<MyFormData>(new());
```

And update the preview method to retrieve localized string instead of `LocalSet`:

```C#
// Pass null to use the default language, set above
var errorMessage = field.Preview(value, null);
if (errorMessage is not null)
{
    Console.WriteLine(errorMessage);
}
else
{
    field.InputValue = value;
    ok = true;
}
```

![Form-Localization](https://github.com/user-attachments/assets/1269a8ba-ae64-48c5-80bc-fe586b70e471)

_[Back to contents](#Contents)_


## View Localization

The solution supports localization of user output. To do this, you do not need to specify anything in the attribute constructor instead of a direct caption and description declaration. In addition, this code looks neater.

```C#
public class MyFormData
{
    [TextInput()]
    public string Name { get; set; } = "None";

    [IntInput(18, 99)]
    public int Age { get; set; } = 18;

    [SelectData(nameof(GetProfessions))]
    public Profession Profession { get; set; } = Profession.Unknown;

    public List<SelectValue> GetProfessions() => [ new("d", Profession.Doctor), new("f", Profession.Fireman), new("p", Profession.Programmer) ];

    public override string ToString() => $"Name: {Name}\nAge: {Age}\nProfession: {Profession}";
}
```

To ensure correct resolution of localization resources, you need to add a file to the `Resources/Locals` folder using the following rule: `{lang}*{name}.json` _(You can read more about creating localization files on the [project page](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations/wiki#Create-Language-Pack))_.

In this file you must register all the required keys for all forms of your application. Keys are created according to the following rule: `{prefix}.{class}.{property}.{caption|description}`.

- The `prefix` is set via `Locals.NamespacePrefix` and is `iforms` by default.
- The `class` is the name of the form data class this property is used for.
- The `property` is the name of the property the caption or description is provided for.

For our example, localization for English will look like this:

`Resources/Locals/en-myform.json`

```JSON
{
	"iforms.MyFormData.Name.caption": "Name",
	"iforms.MyFormData.Name.description": "Enter your name",
	"iforms.MyFormData.Age.caption": "Age",
	"iforms.MyFormData.Age.description": "Enter your age",
	"iforms.MyFormData.Profession.caption": "Profession",
	"iforms.MyFormData.Profession.description": "Select your profession (d - doctor, f - fireman, p - programmer)"
}
```

In this case, the result will be similar to the previous one:

![Localized-Form-View](https://github.com/user-attachments/assets/17f943a4-dc23-41a5-8f33-125d941ea2c5)

_[Back to contents](#Contents)_


# Dependents

Form settings also allow you to sign input fields to change data in other fields. For example, for some reason, we want to limit the age of all users with the letter 'j' in their name: they must be older than 24.

To do this, we can use the following construction: add the `DependentReference` attribute to the master field, in which we should specify:
- Which method would be called when changing the value of the master field
- Which fields depend on the master field.
- The Boolean variable in this case indicates whether erroneous input should be ignored. If set to `true`, this method will only be called if the master field value has been successfully updated.

```C#
public class MyFormData
{
    [TextInput()]
    // Master field (method, ignoreError, [ slaves ])
    [DependentReference(nameof(OnNamePicked), false, [nameof(Age)])]
    public string Name { get; set; } = "None";

    [IntInput(18, 99)]
    public int Age { get; set; } = 18;

    public void OnNamePicked(InputPartBase master, InputPartBase slave)
    {
        if (master.InputValue?.ToString()?.Contains('j') ?? false && slave.PropertyInfo.Name == nameof(Age))
            (slave.Meta as IntInputAttribute)!.MinValue = 24;
    }
}
```

The signature of a called subscriber method consists of two `InputPartBase ` classes: a master, whose value has changed, and a slave (called for each of the slave properties).

In this method, we can influence both fields in the following ways:
- Change several available properties of the field (see more about [Input Parts](#https://github.com/SKitLs-dev/SKitLs.Data.InputForms/wiki#Input-Parts), for example, change the current value via InputValue)
- Update the data of the meta-attribute responsible for generating the input field, for example, update restrictions.

After adding a dependency, the previously written code will be automatically updated:

![Dependent-Update](https://github.com/user-attachments/assets/7ecd598e-2883-4287-a4bb-066adbb33a00)

_[Back to contents](#Contents)_


# RU

В этом примере мы создадим просто форму для ввода данных пользователя MyDataForm, которая определяет 3 типа данных: имя пользователя (строка), возраст (число с ограничением от 18 до 99) и профессия пользователя (выбор из списка). Присвоим полям данные по умолчанию для наглядности примера.

Теперь если мы создадим форму на основе MyFormData и выедем её свойства, то мы увидим, что они идентичны свойствам класса данных формы.

Для организации ввода-вывода реализуем цикл по полям для ввода нашей формы.
Запрошенный у пользователя ввод проверяется с помощью метда поля Preview. Этот метод возвращает информацию о нарушении ограничений ввода: если правила были нарушены, то выводим информацию об ошибке. Если же правила отвечают заданным требованиям, то присваиваем перменной заданное значение.

В этом случае ввод-вывод в консоли будет выглядеть следующим образом.

Обратите внимание, что после непосредственного ввода данных обновляются только поля формы ввода, при этом исходные данные остаются неизменными.
Данное ограничение нужно для того, чтобы не нарушить целостность исходных данных в процессе ввода новых данных. Чтобы обновить исходные данные вызовите метод Ч, который вернёт вам оригинальный класс с обновлёнными данными. После этого его можно сохранить или передать дальше в код.

Формы поддерживают локализацию. Первая и самая простая для применения локализация - локализация сообщений об ошибке. Чтобы использовать возможности локализация, задайте Л при создании формы, либо задайте статичное свойство ДЛ - оно автоматически будет применятся ко всем создаваемым формам.

По умолчанию при установки пакета должна создаться папка Ресурсес/Locals, которая будет содержать файлы локализации. Вам необходимо обновить свойство "Копировать в выходной каталог" на Истина, чтобы включить требуемые локализации в итоговый проект. Кроме того, вы можете самостоятельно скачать исходные файлы локализации, если вам нужна более тонкая настройка и возможность редактирования файлов.

Кроме того, решение поддерживает локализацию пользовательского вывода. Для этого в конструкторе атрибута ничего не нужно указывать вместо прямого объявления caption и описание.

Чтобы обеспечить правильное разрешение ресурсов локализации, необходимо в папку Ч добавить файл по следующему правилу: {lang}*{name}.json. В этом файле необходимо прописать все требуемые ключи всех форм вашего приложения. Ключи создаются по следующему правилу: {prefix}.{class}.{property}.caption или description. Подробнее о создании файлов локализации можно прочитать на странице проекта. Для нашего примера локализация для английского языка будет выглядеть следующим образом:

Настройки формы также позволяют подписать поля ввода на изменение данных в других полях. Например, по какой-либо причине мы хотим ограничить по возрасту всех пользователей с буквой джей в имени: они должны быть старше 24. Для этого можно использовать следующую конструкцию: в мастер-поле добавим аттрибут Ч, в котором пропишем, какой метод будет вызываться при изменении значения мастер-поля и какие поля зависят от мастер-поля. Булева переменная в данном случае показывает, требуется ли игнорировать ошибочный ввод. Если установлено на истина, то данный метод будет вызыван только если значение мастер-поля было успешно обновлено.

Сигнатура вызываемого метода-подписчика состояит из двух А классов: мастер, чьё значение поменялось, и slave, для каждого из подчинённых свойств. В этом методе мы можем влиять на оба поля следующими способами: изменять все доступные свойства поля (см С, например, изменить текущее значение через InputValue) или обновить данные мета-аттрибута, отвечающего за формирование поля ввода, например, обновить ограничения.

_[Back to contents](#Contents)_