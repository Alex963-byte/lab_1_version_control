ЛАБОРАТОРНА РОБОТА №2
Тема: Создание веб-приложений с помощью ASP.NET Core MVC
Виконав: Куринський Олександр
Група: АІ-232
Варіант 14
Мета роботи: Ознайомлення з основними етапами розробки веб-застосунків на
основі ASP.NET Core MVC у середовищі Microsoft Visual Studio.NET та вивчення
структури проекту.
1)
Створення контролера ResolveController У папці Controllers створено файл
ResolveController.cs. Назва контролера обов'язково має закінчуватися словом
Controller для коректної ідентифікації системою.
using Microsoft.AspNetCore.Mvc;
namespace WebApplication.Controllers
{
public class ResolveController : Controller
{
public IActionResult Index()
{
return View();
}
}
}
2)
У папці Views створено підпапку Resolve, а в ній — файл Index.cshtml. Сторінка
наповнена інформацією з використанням елементів Bootstrap для оформлення.
@{
ViewData["Title"] = "Інформаційна сторінка Resolve";
}
<div class="container mt-5">
<div class="jumbotron shadow p-4 mb-4 bg-light">
<h1 class="display-4 text-primary">Сторінка Resolve</h1>
<p class="lead">Це нове представлення, створене в межах лабораторної роботи
№2.
</p>
<hr class="my-4">
<p>Тут відображається детальна інформація про взаємодію компонентів MVC.</p>
<img src="~/images/mvc_scheme.png" class="img-fluid rounded" alt="Схема MVC">
</div>
</div>
3)
У файлі Views/Home/Index.cshtml (представлення контролера Home) додано
посилання на нову сторінку. Для цього використано спеціальні допоміжні атрибути
(Tag Helpers) asp-action та asp-controller
<div class="text-center">
<h2 class="mt-4">Перехід до нових компонентів</h2>
<a class="btn btn-success btn-lg"
asp-controller="Resolve"
asp-action="Index">
Відкрити сторінку Resolve
</a>
</div>
Висновок
Під час виконання роботи було опановано механізм взаємодії елементів архітектури
Model-View-Controller. Я навчився створювати нові контролери, генерувати для них
представлення та пов'язувати їх за допомогою атрибутів навігації ASP.NET Core.
Використання патерну MVC дозволило чітко розмежувати логіку обробки запитів та
візуальне відображення даних.
