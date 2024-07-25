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

# Localizing Form

Forms support localization (via [SKitLs.Utils.Localizations](https://github.com/SKitLs-dev/SKitLs.Utils.Localizations)). The first and easiest localization to use is error message localization. To use localization capabilities, pass`ILocalizator` when creating a form, or set a static `DefaultLocalizator` property - it will automatically be applied to all created forms.

```C#
var localizator = new StoredLocalizator("Resources/Locals");

MyInputForm = new InputForm<MyFormData>(new(), localizator: localizator);

// OR

InputForm.DefaultLocalizator = localizator;
MyInputForm = new InputForm<MyFormData>(new());
```

![Form-Localization](https://github.com/user-attachments/assets/1269a8ba-ae64-48c5-80bc-fe586b70e471)

# RU
В этом примере мы создадим просто форму для ввода данных пользователя MyDataForm, которая определяет 3 типа данных: имя пользователя (строка), возраст (число с ограничением от 18 до 99) и профессия пользователя (выбор из списка). Присвоим полям данные по умолчанию для наглядности примера.

Теперь если мы создадим форму на основе MyFormData и выедем её свойства, то мы увидим, что они идентичны свойствам класса данных формы.

Для организации ввода-вывода реализуем цикл по полям для ввода нашей формы.
Запрошенный у пользователя ввод проверяется с помощью метда поля Preview. Этот метод возвращает информацию о нарушении ограничений ввода: если правила были нарушены, то выводим информацию об ошибке. Если же правила отвечают заданным требованиям, то присваиваем перменной заданное значение.

В этом случае ввод-вывод в консоли будет выглядеть следующим образом.

Обратите внимание, что после непосредственного ввода данных обновляются только поля формы ввода, при этом исходные данные остаются неизменными.
Данное ограничение нужно для того, чтобы не нарушить целостность исходных данных в процессе ввода новых данных. Чтобы обновить исходные данные вызовите метод Ч, который вернёт вам оригинальный класс с обновлёнными данными. После этого его можно сохранить или передать дальше в код.

Формы поддерживают локализацию. Первая и самая простая для применения локализация - локализация сообщений об ошибке. Чтобы использовать возможности локализация, задайте Л при создании формы, либо задайте статичное свойство ДЛ - оно автоматически будет применятся ко всем создаваемым формам.