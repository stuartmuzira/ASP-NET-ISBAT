# ASP-NET
ASP NET

# ASP.NET Core MVC Practical Solutions (Questions 1 to 11)

## Read this first

**Honest note on testing:** my environment has no .NET SDK, so I could not compile or run these projects. I wrote them against standard .NET 8 conventions (they also work on .NET 9 and 10) and checked each file line by line, but if anything fails on your machine, paste the exact error and I will fix it.

**Requirements:** .NET SDK 8 or newer (`dotnet --version`), Visual Studio 2022 or VS Code, and a browser.

**Conventions used in every solution**
- Each question is its own project. The project name equals the root namespace (for example `BookCrud`). If you choose another project name, change every `namespace` and `using` that mentions the old name.
- Create the project with the command shown, then add or replace the files listed. All paths are relative to the project folder.
- Run with `dotnet run` inside the project folder, then open the `http://localhost:xxxx` address printed in the console. In Visual Studio press **F5**.
- Where I say "change the default route", open `Program.cs`, find `pattern: "{controller=Home}/{action=Index}/{id?}"` and replace `Home` and `Index` as stated, so the app opens on your page straight away.

---

## Common setup for the Entity Framework questions (Q5, Q6, Q7, Q11)

I use **SQLite** so the apps run on any machine with no database server. To keep it simple the database file is created automatically at startup (`EnsureCreated`), so you do not need migration commands. Do these four steps once in each EF project, replacing `ProjectName` with that project's name.

**1. Add the package.** Use the same major version as your SDK (8, 9 or 10):
```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 8.0.*
```
(For SDK 9 use `9.0.*`, for SDK 10 use `10.0.*`.)

**2. Replace `appsettings.json`:**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=app.db"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

**3. Edit `Program.cs`.** Add these two `using` lines at the very top:
```csharp
using ProjectName.Data;
using Microsoft.EntityFrameworkCore;
```
Add this line after `var builder = WebApplication.CreateBuilder(args);`:
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")));
```
Add this block right after `var app = builder.Build();`:
```csharp
using (var scope = app.Services.CreateScope())
{
    scope.ServiceProvider.GetRequiredService<AppDbContext>().Database.EnsureCreated();
}
```

**4. Change the default route** as described in each question.

**If your lecturer wants SQL Server instead:** install `Microsoft.EntityFrameworkCore.SqlServer`, use `options.UseSqlServer(...)`, and set the connection string to
`"Server=(localdb)\\MSSQLLocalDB;Database=MyAppDb;Trusted_Connection=True;TrustServerCertificate=True"`.
Nothing else in the code changes.

**If you want real migrations:** `dotnet tool install --global dotnet-ef`, `dotnet add package Microsoft.EntityFrameworkCore.Design`, then `dotnet ef migrations add Initial` and `dotnet ef database update`, and replace `EnsureCreated()` with `Migrate()`. Delete `app.db` first when switching.

---

# Question 1: User Registration Form

**Create:** `dotnet new mvc -n UserRegistration` then `cd UserRegistration`

**Models/RegisterViewModel.cs**
```csharp
using System.ComponentModel.DataAnnotations;

namespace UserRegistration.Models;

public class RegisterViewModel
{
    [Required(ErrorMessage = "Name is required.")]
    [Display(Name = "Name")]
    public string Name { get; set; } = string.Empty;

    [Required(ErrorMessage = "Password is required.")]
    [DataType(DataType.Password)]
    public string Password { get; set; } = string.Empty;

    [Required(ErrorMessage = "Please confirm your password.")]
    [DataType(DataType.Password)]
    [Display(Name = "Confirm Password")]
    [Compare("Password", ErrorMessage = "Password and Confirm Password do not match.")]
    public string ConfirmPassword { get; set; } = string.Empty;

    [Required(ErrorMessage = "Age is required.")]
    [Range(21, 30, ErrorMessage = "Age must be between 21 and 30.")]
    public int? Age { get; set; }

    [Required(ErrorMessage = "Email ID is required.")]
    [EmailAddress(ErrorMessage = "Enter a valid email address.")]
    [Display(Name = "Email ID")]
    public string EmailId { get; set; } = string.Empty;

    [Required(ErrorMessage = "User ID is required.")]
    [RegularExpression(@"^(?=.*[A-Z])(?=.*\d).{7,20}$",
        ErrorMessage = "User ID must be 7 to 20 characters with at least one uppercase letter and one digit.")]
    [Display(Name = "User ID")]
    public string UserId { get; set; } = string.Empty;
}
```

**Controllers/AccountController.cs**
```csharp
using Microsoft.AspNetCore.Mvc;
using UserRegistration.Models;

namespace UserRegistration.Controllers;

public class AccountController : Controller
{
    [HttpGet]
    public IActionResult Register() => View();

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Register(RegisterViewModel model)
    {
        if (!ModelState.IsValid)
        {
            return View(model);   // redisplay with error messages
        }

        // A real app would hash the password and save the user here.
        TempData["Name"] = model.Name;
        return RedirectToAction(nameof(Success));
    }

    public IActionResult Success() => View();
}
```

**Views/Account/Register.cshtml**
```cshtml
@model RegisterViewModel
@{
    ViewData["Title"] = "Register";
}

<h2>User Registration</h2>

<form asp-action="Register" method="post" class="col-md-6">
    <div asp-validation-summary="ModelOnly" class="text-danger"></div>

    <div class="mb-3">
        <label asp-for="Name" class="form-label"></label>
        <input asp-for="Name" class="form-control" />
        <span asp-validation-for="Name" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="Password" class="form-label"></label>
        <input asp-for="Password" class="form-control" />
        <span asp-validation-for="Password" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="ConfirmPassword" class="form-label"></label>
        <input asp-for="ConfirmPassword" class="form-control" />
        <span asp-validation-for="ConfirmPassword" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="Age" class="form-label"></label>
        <input asp-for="Age" class="form-control" />
        <span asp-validation-for="Age" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="EmailId" class="form-label"></label>
        <input asp-for="EmailId" class="form-control" />
        <span asp-validation-for="EmailId" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="UserId" class="form-label"></label>
        <input asp-for="UserId" class="form-control" />
        <span asp-validation-for="UserId" class="text-danger"></span>
    </div>

    <button type="submit" class="btn btn-primary">Register</button>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Account/Success.cshtml**
```cshtml
@{
    ViewData["Title"] = "Success";
}
<div class="alert alert-success mt-3">
    Registration successful. Welcome, @TempData["Name"]!
</div>
<a asp-action="Register" class="btn btn-secondary">Register another user</a>
```

**Default route:** `{controller=Account}/{action=Register}/{id?}`

**How it works:** the data annotations on the model define every rule. The `<partial name="_ValidationScriptsPartial" />` line loads jQuery Validation so errors show instantly in the browser, and `ModelState.IsValid` repeats the check on the server. `Age` is `int?` so an empty box gives "Age is required" instead of a default of 0. The regex `(?=.*[A-Z])(?=.*\d).{7,20}` means: contains an uppercase letter, contains a digit, 7 to 20 characters.

---

# Question 2: Item Selection and Cost Calculator

**Create:** `dotnet new mvc -n CostCalculator` then `cd CostCalculator`

**Models/ShopItem.cs**
```csharp
namespace CostCalculator.Models;

public class ShopItem
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int Price { get; set; }
    public string Image { get; set; } = "~/images/placeholder.svg";
}
```

**Controllers/ShopController.cs**
```csharp
using CostCalculator.Models;
using Microsoft.AspNetCore.Mvc;

namespace CostCalculator.Controllers;

public class ShopController : Controller
{
    public IActionResult Index()
    {
        var items = new List<ShopItem>
        {
            new() { Id = 1, Name = "Apple",  Price = 1500, Image = "~/images/apple.svg" },
            new() { Id = 2, Name = "Orange", Price = 1000, Image = "~/images/orange.svg" },
            new() { Id = 3, Name = "Banana", Price = 500,  Image = "~/images/banana.svg" }
        };
        return View(items);
    }
}
```

**Images.** Create these four files in `wwwroot/images/`:

`apple.svg`
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><circle cx="75" cy="88" r="50" fill="#e53935"/><rect x="72" y="22" width="6" height="26" fill="#5d4037"/><ellipse cx="97" cy="32" rx="18" ry="9" fill="#43a047"/></svg>
```
`orange.svg`
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><circle cx="75" cy="80" r="52" fill="#fb8c00"/><ellipse cx="75" cy="30" rx="14" ry="7" fill="#43a047"/></svg>
```
`banana.svg`
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><path d="M25 45 Q75 150 130 50 Q85 105 25 45Z" fill="#fdd835" stroke="#f9a825" stroke-width="3"/></svg>
```
`placeholder.svg`
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><rect width="150" height="150" fill="#e0e0e0"/><text x="75" y="88" font-size="48" text-anchor="middle" fill="#9e9e9e">?</text></svg>
```

**Views/Shop/Index.cshtml**
```cshtml
@model List<ShopItem>
@{
    ViewData["Title"] = "Cost Calculator";
}

<h2>Item Selection and Cost Calculator</h2>

<div class="row g-4">
    <div class="col-md-4">
        <label for="itemList" class="form-label fw-bold">Items</label>
        <select id="itemList" size="8" class="form-select">
            @foreach (var item in Model)
            {
                <option value="@item.Id" data-price="@item.Price" data-image="@Url.Content(item.Image)">@item.Name</option>
            }
        </select>

        <div class="mt-3">
            <input id="newName" class="form-control mb-2" placeholder="New item name" />
            <input id="newPrice" type="number" min="1" class="form-control mb-2" placeholder="Unit price" />
            <input id="newImage" class="form-control mb-2" placeholder="Image URL (optional)" />
            <button type="button" id="addBtn" class="btn btn-outline-primary">Add Item to List</button>
        </div>
    </div>

    <div class="col-md-3 text-center">
        <label class="form-label fw-bold d-block">Image</label>
        <img id="itemImage" src="~/images/placeholder.svg" alt="Item image"
             class="img-thumbnail" style="width:160px;height:160px;object-fit:contain;" />
    </div>

    <div class="col-md-5">
        <div class="mb-3">
            <label for="txtPrice" class="form-label fw-bold">Price</label>
            <input id="txtPrice" class="form-control" readonly />
        </div>
        <div class="mb-3">
            <label for="txtQuantity" class="form-label fw-bold">Quantity</label>
            <input id="txtQuantity" type="number" min="1" class="form-control" />
        </div>
        <button type="button" id="calcBtn" class="btn btn-success mb-3">Calculate</button>
        <div class="mb-3">
            <label for="txtTotal" class="form-label fw-bold">Total Cost</label>
            <input id="txtTotal" class="form-control" readonly />
        </div>
        <div id="msg" class="text-danger"></div>
    </div>
</div>

@section Scripts {
    <script>
        const list = document.getElementById('itemList');
        const price = document.getElementById('txtPrice');
        const qty = document.getElementById('txtQuantity');
        const total = document.getElementById('txtTotal');
        const img = document.getElementById('itemImage');
        const msg = document.getElementById('msg');
        const placeholder = '@Url.Content("~/images/placeholder.svg")';

        img.onerror = () => { img.src = placeholder; };

        // Show price and image when an item is selected
        list.addEventListener('change', () => {
            const opt = list.options[list.selectedIndex];
            if (!opt) return;
            price.value = opt.dataset.price;
            img.src = opt.dataset.image || placeholder;
            img.alt = opt.text;
            total.value = '';
            msg.textContent = '';
        });

        // Add a new item to the list box
        document.getElementById('addBtn').addEventListener('click', () => {
            const name = document.getElementById('newName').value.trim();
            const p = parseFloat(document.getElementById('newPrice').value);
            const image = document.getElementById('newImage').value.trim();

            if (!name || isNaN(p) || p <= 0) {
                msg.textContent = 'Enter an item name and a valid price.';
                return;
            }
            const opt = new Option(name, Date.now());
            opt.dataset.price = p;
            opt.dataset.image = image || placeholder;
            list.add(opt);

            document.getElementById('newName').value = '';
            document.getElementById('newPrice').value = '';
            document.getElementById('newImage').value = '';
            msg.textContent = '';
        });

        // Compute total cost when Calculate is clicked
        document.getElementById('calcBtn').addEventListener('click', () => {
            if (list.selectedIndex < 0) {
                msg.textContent = 'Select an item first.';
                return;
            }
            const q = parseInt(qty.value, 10);
            const p = parseFloat(price.value);
            if (isNaN(q) || q <= 0) {
                msg.textContent = 'Enter a quantity greater than 0.';
                return;
            }
            msg.textContent = '';
            total.value = (p * q).toLocaleString();
        });
    </script>
}
```

**Default route:** `{controller=Shop}/{action=Index}/{id?}`

**How it works:** the controller supplies the starting items; each `<option>` carries its price and image path in `data-` attributes. Selecting an item fills the Price textbox and swaps the image. "Add Item" appends a new option to the list box at runtime. "Calculate" multiplies price by quantity and shows the result immediately with no page reload. (This question is pure interface behaviour, so JavaScript is the right tool.)

---

# Question 3: Customer Feedback Form

**Create:** `dotnet new mvc -n FeedbackApp` then `cd FeedbackApp`

**Models/Feedback.cs**
```csharp
using System.ComponentModel.DataAnnotations;

namespace FeedbackApp.Models;

public class Feedback
{
    [Required(ErrorMessage = "Customer ID is required.")]
    [Display(Name = "Customer ID")]
    public string CustomerId { get; set; } = string.Empty;

    [Required(ErrorMessage = "Customer name is required.")]
    [Display(Name = "Customer Name")]
    public string CustomerName { get; set; } = string.Empty;

    [Required(ErrorMessage = "Email address is required.")]
    [EmailAddress(ErrorMessage = "Enter a valid email address.")]
    [Display(Name = "Email Address")]
    public string Email { get; set; } = string.Empty;

    [Required(ErrorMessage = "Mobile number is required.")]
    [RegularExpression(@"^\+?[0-9]{10,13}$", ErrorMessage = "Enter a valid mobile number (10 to 13 digits).")]
    [Display(Name = "Mobile Number")]
    public string Mobile { get; set; } = string.Empty;

    [Required(ErrorMessage = "Please enter a comment.")]
    [StringLength(1000, ErrorMessage = "Comment must be 1000 characters or fewer.")]
    public string Comment { get; set; } = string.Empty;

    public DateTime SubmittedOn { get; set; } = DateTime.Now;
}
```

**Controllers/FeedbackController.cs**
```csharp
using FeedbackApp.Models;
using Microsoft.AspNetCore.Mvc;

namespace FeedbackApp.Controllers;

public class FeedbackController : Controller
{
    // Simple in-memory store (cleared when the app restarts)
    private static readonly List<Feedback> _store = new();
    private static readonly object _lock = new();

    [HttpGet]
    public IActionResult Create() => View();

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Create(Feedback feedback)
    {
        if (!ModelState.IsValid)
        {
            return View(feedback);
        }

        feedback.SubmittedOn = DateTime.Now;
        lock (_lock)
        {
            _store.Add(feedback);
        }
        return RedirectToAction(nameof(ThankYou));
    }

    public IActionResult ThankYou() => View();

    public IActionResult All()
    {
        List<Feedback> copy;
        lock (_lock)
        {
            copy = _store.ToList();
        }
        return View(copy);
    }
}
```

**Views/Feedback/Create.cshtml**
```cshtml
@model Feedback
@{
    ViewData["Title"] = "Customer Feedback";
}

<h2>Customer Feedback Form</h2>

<form asp-action="Create" method="post" class="col-md-6">
    <div asp-validation-summary="ModelOnly" class="text-danger"></div>

    <div class="mb-3">
        <label asp-for="CustomerId" class="form-label"></label>
        <input asp-for="CustomerId" class="form-control" />
        <span asp-validation-for="CustomerId" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="CustomerName" class="form-label"></label>
        <input asp-for="CustomerName" class="form-control" />
        <span asp-validation-for="CustomerName" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="Email" class="form-label"></label>
        <input asp-for="Email" class="form-control" />
        <span asp-validation-for="Email" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="Mobile" class="form-label"></label>
        <input asp-for="Mobile" class="form-control" />
        <span asp-validation-for="Mobile" class="text-danger"></span>
    </div>
    <div class="mb-3">
        <label asp-for="Comment" class="form-label"></label>
        <textarea asp-for="Comment" rows="5" class="form-control"></textarea>
        <span asp-validation-for="Comment" class="text-danger"></span>
    </div>

    <button type="submit" class="btn btn-primary">Submit</button>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Feedback/ThankYou.cshtml**
```cshtml
@{
    ViewData["Title"] = "Thank you";
}
<div class="alert alert-success mt-3">Thank you! Your feedback has been submitted.</div>
<a asp-action="Create" class="btn btn-secondary">Submit another</a>
<a asp-action="All" class="btn btn-outline-primary">View all feedback</a>
```

**Views/Feedback/All.cshtml**
```cshtml
@model List<Feedback>
@{
    ViewData["Title"] = "All Feedback";
}
<h2>Submitted Feedback</h2>
<table class="table table-striped">
    <thead>
        <tr><th>Customer ID</th><th>Name</th><th>Email</th><th>Mobile</th><th>Comment</th><th>Submitted</th></tr>
    </thead>
    <tbody>
        @foreach (var f in Model)
        {
            <tr>
                <td>@f.CustomerId</td>
                <td>@f.CustomerName</td>
                <td>@f.Email</td>
                <td>@f.Mobile</td>
                <td>@f.Comment</td>
                <td>@f.SubmittedOn.ToString("g")</td>
            </tr>
        }
    </tbody>
</table>
```

**Default route:** `{controller=Feedback}/{action=Create}/{id?}`

**How it works:** `<textarea asp-for="Comment">` gives the multiline comment box. The Submit button posts the form; the controller validates, stores the feedback, and redirects to a thank-you page (Post/Redirect/Get, which stops duplicate submissions on refresh). `All` shows what has been submitted. To persist feedback in a database, use the EF pattern from Question 5.

---

# Question 4: HTML Helpers Demonstration

**Create:** `dotnet new mvc -n HtmlHelpersDemo` then `cd HtmlHelpersDemo`

**Models/HelperDemoModel.cs**
```csharp
using System.ComponentModel.DataAnnotations;

namespace HtmlHelpersDemo.Models;

public class HelperDemoModel
{
    public int Id { get; set; }

    [Display(Name = "Full Name")]
    public string? FullName { get; set; }

    [DataType(DataType.EmailAddress)]
    [Display(Name = "Email Address")]
    public string? Email { get; set; }

    public string? Biography { get; set; }

    [DataType(DataType.Password)]
    public string? Password { get; set; }

    [Display(Name = "I accept the terms")]
    public bool AcceptTerms { get; set; }

    public string? Gender { get; set; }

    public string? Country { get; set; }

    public List<string>? Hobbies { get; set; }
}
```
(The text properties are `string?` on purpose. A non-nullable `string` would be treated as required, and this demo form has no validation.)

**Controllers/DemoController.cs**
```csharp
using HtmlHelpersDemo.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace HtmlHelpersDemo.Controllers;

public class DemoController : Controller
{
    [HttpGet]
    public IActionResult Index()
    {
        ViewBag.Countries = new List<SelectListItem>
        {
            new("Uganda", "UG"),
            new("Kenya", "KE"),
            new("Tanzania", "TZ"),
            new("Rwanda", "RW")
        };
        ViewBag.HobbyList = new List<SelectListItem>
        {
            new("Reading", "Reading"),
            new("Football", "Football"),
            new("Music", "Music"),
            new("Coding", "Coding")
        };

        return View(new HelperDemoModel { Id = 101 });
    }

    [HttpPost]
    public IActionResult Submit(HelperDemoModel model)
    {
        return View("Result", model);
    }
}
```

**Views/Demo/Index.cshtml**
```cshtml
@model HelperDemoModel
@using Microsoft.AspNetCore.Mvc.Rendering
@{
    ViewData["Title"] = "HTML Helpers";
    var countries = (IEnumerable<SelectListItem>)ViewBag.Countries;
    var hobbies = (IEnumerable<SelectListItem>)ViewBag.HobbyList;
}

<h2>HTML Helpers Demonstration</h2>

@using (Html.BeginForm("Submit", "Demo", FormMethod.Post, new { @class = "col-md-7" }))
{
    @* HiddenField *@
    @Html.HiddenFor(m => m.Id)

    <div class="mb-3">
        @* DisplayName *@
        <label class="form-label">@Html.DisplayNameFor(m => m.FullName)</label>
        @* TextBox *@
        @Html.TextBoxFor(m => m.FullName, new { @class = "form-control" })
    </div>

    <div class="mb-3">
        <label class="form-label">@Html.DisplayNameFor(m => m.Email)</label>
        @* Editor (picks an email input because of [DataType(DataType.EmailAddress)]) *@
        @Html.EditorFor(m => m.Email, new { htmlAttributes = new { @class = "form-control" } })
    </div>

    <div class="mb-3">
        <label class="form-label">@Html.DisplayNameFor(m => m.Biography)</label>
        @* TextArea *@
        @Html.TextAreaFor(m => m.Biography, 4, 40, new { @class = "form-control" })
    </div>

    <div class="mb-3">
        <label class="form-label">@Html.DisplayNameFor(m => m.Password)</label>
        @* Password *@
        @Html.PasswordFor(m => m.Password, new { @class = "form-control" })
    </div>

    <div class="mb-3 form-check">
        @* CheckBox *@
        @Html.CheckBoxFor(m => m.AcceptTerms, new { @class = "form-check-input" })
        <label class="form-check-label">@Html.DisplayNameFor(m => m.AcceptTerms)</label>
    </div>

    <div class="mb-3">
        <label class="form-label d-block">@Html.DisplayNameFor(m => m.Gender)</label>
        @* RadioButton *@
        <div class="form-check form-check-inline">
            @Html.RadioButtonFor(m => m.Gender, "Male", new { @class = "form-check-input", id = "g1" })
            <label class="form-check-label" for="g1">Male</label>
        </div>
        <div class="form-check form-check-inline">
            @Html.RadioButtonFor(m => m.Gender, "Female", new { @class = "form-check-input", id = "g2" })
            <label class="form-check-label" for="g2">Female</label>
        </div>
    </div>

    <div class="mb-3">
        <label class="form-label">@Html.DisplayNameFor(m => m.Country)</label>
        @* DropDownList *@
        @Html.DropDownListFor(m => m.Country, countries, "-- Select a country --", new { @class = "form-select" })
    </div>

    <div class="mb-3">
        <label class="form-label">@Html.DisplayNameFor(m => m.Hobbies) (hold Ctrl to select several)</label>
        @* ListBox *@
        @Html.ListBoxFor(m => m.Hobbies, hobbies, new { @class = "form-select", size = 4 })
    </div>

    <button type="submit" class="btn btn-primary">Submit</button>
}
```

**Views/Demo/Result.cshtml**
```cshtml
@model HelperDemoModel
@{
    ViewData["Title"] = "Result";
}

<h2>Submitted Values</h2>
<dl class="row">
    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.Id)</dt>
    <dd class="col-sm-9">@Html.DisplayFor(m => m.Id)</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.FullName)</dt>
    <dd class="col-sm-9">@Html.DisplayFor(m => m.FullName)</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.Email)</dt>
    <dd class="col-sm-9">@Html.DisplayFor(m => m.Email)</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.Biography)</dt>
    <dd class="col-sm-9">@Html.DisplayFor(m => m.Biography)</dd>

    <dt class="col-sm-3">Password length</dt>
    <dd class="col-sm-9">@(Model.Password?.Length ?? 0) characters</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.AcceptTerms)</dt>
    <dd class="col-sm-9">@(Model.AcceptTerms ? "Yes" : "No")</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.Gender)</dt>
    <dd class="col-sm-9">@Html.DisplayFor(m => m.Gender)</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.Country)</dt>
    <dd class="col-sm-9">@Html.DisplayFor(m => m.Country)</dd>

    <dt class="col-sm-3">@Html.DisplayNameFor(m => m.Hobbies)</dt>
    <dd class="col-sm-9">@(Model.Hobbies == null ? "None" : string.Join(", ", Model.Hobbies))</dd>
</dl>
<a asp-action="Index" class="btn btn-secondary">Back</a>
```

**Default route:** `{controller=Demo}/{action=Index}/{id?}`

**Helper summary** (strongly typed form used above, with the loosely typed equivalent):

| Requirement | Used above | Loosely typed version |
|---|---|---|
| TextBox | `Html.TextBoxFor(m => m.FullName)` | `Html.TextBox("FullName")` |
| TextArea | `Html.TextAreaFor(...)` | `Html.TextArea("Biography")` |
| Password | `Html.PasswordFor(...)` | `Html.Password("Password")` |
| HiddenField | `Html.HiddenFor(m => m.Id)` | `Html.Hidden("Id", 101)` |
| CheckBox | `Html.CheckBoxFor(...)` | `Html.CheckBox("AcceptTerms")` |
| RadioButton | `Html.RadioButtonFor(m => m.Gender, "Male")` | `Html.RadioButton("Gender", "Male")` |
| DropDownList | `Html.DropDownListFor(...)` | `Html.DropDownList("Country", items)` |
| ListBox | `Html.ListBoxFor(...)` | `Html.ListBox("Hobbies", items)` |
| DisplayName | `Html.DisplayNameFor(...)` | `Html.DisplayName("FullName")` |
| Editor | `Html.EditorFor(...)` | `Html.Editor("Email")` |

---

# Question 5: Book CRUD Application

**Create:** `dotnet new mvc -n BookCrud` then `cd BookCrud`, then complete the **Common setup** above (project name `BookCrud`).

**Models/Book.cs**
```csharp
using System.ComponentModel.DataAnnotations;

namespace BookCrud.Models;

public class Book
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Title is required.")]
    [StringLength(150, MinimumLength = 2, ErrorMessage = "Title must be 2 to 150 characters.")]
    public string Title { get; set; } = string.Empty;

    [Required(ErrorMessage = "Author is required.")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Author must be 2 to 100 characters.")]
    public string Author { get; set; } = string.Empty;

    [Required(ErrorMessage = "Year is required.")]
    [Range(1000, 2100, ErrorMessage = "Year must be between 1000 and 2100.")]
    public int? Year { get; set; }
}
```

**Data/AppDbContext.cs**
```csharp
using BookCrud.Models;
using Microsoft.EntityFrameworkCore;

namespace BookCrud.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Book> Books => Set<Book>();
}
```

**Controllers/BooksController.cs**
```csharp
using BookCrud.Data;
using BookCrud.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace BookCrud.Controllers;

public class BooksController : Controller
{
    private readonly AppDbContext _context;

    public BooksController(AppDbContext context)
    {
        _context = context;
    }

    // READ (list)
    public async Task<IActionResult> Index()
    {
        return View(await _context.Books.OrderBy(b => b.Title).ToListAsync());
    }

    // READ (one)
    public async Task<IActionResult> Details(int? id)
    {
        if (id == null) return NotFound();
        var book = await _context.Books.FirstOrDefaultAsync(b => b.Id == id);
        if (book == null) return NotFound();
        return View(book);
    }

    // CREATE
    public IActionResult Create() => View();

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Create([Bind("Title,Author,Year")] Book book)
    {
        if (ModelState.IsValid)
        {
            _context.Add(book);
            await _context.SaveChangesAsync();
            TempData["Message"] = "Book added.";
            return RedirectToAction(nameof(Index));
        }
        return View(book);
    }

    // UPDATE
    public async Task<IActionResult> Edit(int? id)
    {
        if (id == null) return NotFound();
        var book = await _context.Books.FindAsync(id);
        if (book == null) return NotFound();
        return View(book);
    }

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(int id, [Bind("Id,Title,Author,Year")] Book book)
    {
        if (id != book.Id) return NotFound();

        if (ModelState.IsValid)
        {
            try
            {
                _context.Update(book);
                await _context.SaveChangesAsync();
            }
            catch (DbUpdateConcurrencyException)
            {
                if (!await _context.Books.AnyAsync(b => b.Id == book.Id)) return NotFound();
                throw;
            }
            TempData["Message"] = "Book updated.";
            return RedirectToAction(nameof(Index));
        }
        return View(book);
    }

    // DELETE
    public async Task<IActionResult> Delete(int? id)
    {
        if (id == null) return NotFound();
        var book = await _context.Books.FirstOrDefaultAsync(b => b.Id == id);
        if (book == null) return NotFound();
        return View(book);
    }

    [HttpPost, ActionName("Delete"), ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteConfirmed(int id)
    {
        var book = await _context.Books.FindAsync(id);
        if (book != null)
        {
            _context.Books.Remove(book);
            await _context.SaveChangesAsync();
            TempData["Message"] = "Book deleted.";
        }
        return RedirectToAction(nameof(Index));
    }
}
```

**Views/Books/Index.cshtml**
```cshtml
@model IEnumerable<Book>
@{
    ViewData["Title"] = "Books";
}

<h2>Books</h2>

@if (TempData["Message"] != null)
{
    <div class="alert alert-success">@TempData["Message"]</div>
}

<p><a asp-action="Create" class="btn btn-primary">Add New Book</a></p>

<table class="table table-striped">
    <thead>
        <tr><th>Title</th><th>Author</th><th>Year</th><th></th></tr>
    </thead>
    <tbody>
        @foreach (var b in Model)
        {
            <tr>
                <td>@b.Title</td>
                <td>@b.Author</td>
                <td>@b.Year</td>
                <td>
                    <a asp-action="Details" asp-route-id="@b.Id">Details</a> |
                    <a asp-action="Edit" asp-route-id="@b.Id">Edit</a> |
                    <a asp-action="Delete" asp-route-id="@b.Id">Delete</a>
                </td>
            </tr>
        }
    </tbody>
</table>
```

**Views/Books/_Form.cshtml** (shared by Create and Edit)
```cshtml
@model Book

<div asp-validation-summary="ModelOnly" class="text-danger"></div>

<div class="mb-3">
    <label asp-for="Title" class="form-label"></label>
    <input asp-for="Title" class="form-control" />
    <span asp-validation-for="Title" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Author" class="form-label"></label>
    <input asp-for="Author" class="form-control" />
    <span asp-validation-for="Author" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Year" class="form-label"></label>
    <input asp-for="Year" class="form-control" />
    <span asp-validation-for="Year" class="text-danger"></span>
</div>
```

**Views/Books/Create.cshtml**
```cshtml
@model Book
@{
    ViewData["Title"] = "Add Book";
}
<h2>Add Book</h2>

<form asp-action="Create" method="post" class="col-md-6">
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Save</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Books/Edit.cshtml**
```cshtml
@model Book
@{
    ViewData["Title"] = "Edit Book";
}
<h2>Edit Book</h2>

<form asp-action="Edit" method="post" class="col-md-6">
    <input type="hidden" asp-for="Id" />
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Update</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Books/Details.cshtml**
```cshtml
@model Book
@{
    ViewData["Title"] = "Book Details";
}
<h2>Book Details</h2>
<dl class="row">
    <dt class="col-sm-2">Title</dt><dd class="col-sm-10">@Model.Title</dd>
    <dt class="col-sm-2">Author</dt><dd class="col-sm-10">@Model.Author</dd>
    <dt class="col-sm-2">Year</dt><dd class="col-sm-10">@Model.Year</dd>
</dl>
<a asp-action="Edit" asp-route-id="@Model.Id" class="btn btn-primary">Edit</a>
<a asp-action="Index" class="btn btn-secondary">Back to list</a>
```

**Views/Books/Delete.cshtml**
```cshtml
@model Book
@{
    ViewData["Title"] = "Delete Book";
}
<h2>Delete Book</h2>
<h5 class="text-danger">Are you sure you want to delete this book?</h5>
<dl class="row">
    <dt class="col-sm-2">Title</dt><dd class="col-sm-10">@Model.Title</dd>
    <dt class="col-sm-2">Author</dt><dd class="col-sm-10">@Model.Author</dd>
    <dt class="col-sm-2">Year</dt><dd class="col-sm-10">@Model.Year</dd>
</dl>
<form asp-action="Delete" asp-route-id="@Model.Id" method="post">
    <button type="submit" class="btn btn-danger">Delete</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

**Default route:** `{controller=Books}/{action=Index}/{id?}`

**How it works:** the validation attributes on `Book` are enforced in the browser by jQuery Validation and again on the server by `ModelState.IsValid`, before anything reaches the database (this is the "validation before database operations" requirement). `[Bind]` lists only the fields users may submit. Delete uses a GET page to confirm and a POST to act, because a delete must never be triggered by a plain link.

---

# Question 6: Entity Framework Product Application

**Create:** `dotnet new mvc -n ProductEfApp` then `cd ProductEfApp`, then complete the **Common setup** (project name `ProductEfApp`).

**Models/Product.cs**
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ProductEfApp.Models;

public class Product
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Name is required.")]
    [StringLength(100)]
    public string Name { get; set; } = string.Empty;

    [Required(ErrorMessage = "Price is required.")]
    [Range(0.01, 100000000, ErrorMessage = "Price must be greater than 0.")]
    [Column(TypeName = "decimal(18,2)")]
    public decimal Price { get; set; }
}
```

**Data/AppDbContext.cs** (includes starting data, so the list shows rows retrieved from the database)
```csharp
using Microsoft.EntityFrameworkCore;
using ProductEfApp.Models;

namespace ProductEfApp.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>().HasData(
            new Product { Id = 1, Name = "Notebook", Price = 3500m },
            new Product { Id = 2, Name = "Ballpoint Pen", Price = 1000m },
            new Product { Id = 3, Name = "Calculator", Price = 25000m }
        );
    }
}
```

**Controllers/ProductsController.cs**
```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using ProductEfApp.Data;
using ProductEfApp.Models;

namespace ProductEfApp.Controllers;

public class ProductsController : Controller
{
    private readonly AppDbContext _context;

    public ProductsController(AppDbContext context)
    {
        _context = context;
    }

    public async Task<IActionResult> Index()
    {
        return View(await _context.Products.OrderBy(p => p.Name).ToListAsync());
    }

    public IActionResult Create() => View();

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Create([Bind("Name,Price")] Product product)
    {
        if (ModelState.IsValid)
        {
            _context.Add(product);
            await _context.SaveChangesAsync();
            return RedirectToAction(nameof(Index));
        }
        return View(product);
    }

    public async Task<IActionResult> Edit(int? id)
    {
        if (id == null) return NotFound();
        var product = await _context.Products.FindAsync(id);
        if (product == null) return NotFound();
        return View(product);
    }

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(int id, [Bind("Id,Name,Price")] Product product)
    {
        if (id != product.Id) return NotFound();

        if (ModelState.IsValid)
        {
            try
            {
                _context.Update(product);
                await _context.SaveChangesAsync();
            }
            catch (DbUpdateConcurrencyException)
            {
                if (!await _context.Products.AnyAsync(p => p.Id == product.Id)) return NotFound();
                throw;
            }
            return RedirectToAction(nameof(Index));
        }
        return View(product);
    }

    public async Task<IActionResult> Delete(int? id)
    {
        if (id == null) return NotFound();
        var product = await _context.Products.FirstOrDefaultAsync(p => p.Id == id);
        if (product == null) return NotFound();
        return View(product);
    }

    [HttpPost, ActionName("Delete"), ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteConfirmed(int id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product != null)
        {
            _context.Products.Remove(product);
            await _context.SaveChangesAsync();
        }
        return RedirectToAction(nameof(Index));
    }
}
```

**Views/Products/Index.cshtml**
```cshtml
@model IEnumerable<Product>
@{
    ViewData["Title"] = "Products";
}
<h2>Products</h2>
<p><a asp-action="Create" class="btn btn-primary">Add New Product</a></p>

<table class="table table-striped">
    <thead>
        <tr><th>Id</th><th>Name</th><th>Price</th><th></th></tr>
    </thead>
    <tbody>
        @foreach (var p in Model)
        {
            <tr>
                <td>@p.Id</td>
                <td>@p.Name</td>
                <td>@p.Price.ToString("N2")</td>
                <td>
                    <a asp-action="Edit" asp-route-id="@p.Id">Edit</a> |
                    <a asp-action="Delete" asp-route-id="@p.Id">Delete</a>
                </td>
            </tr>
        }
    </tbody>
</table>
```

**Views/Products/_Form.cshtml**
```cshtml
@model Product

<div asp-validation-summary="ModelOnly" class="text-danger"></div>

<div class="mb-3">
    <label asp-for="Name" class="form-label"></label>
    <input asp-for="Name" class="form-control" />
    <span asp-validation-for="Name" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Price" class="form-label"></label>
    <input asp-for="Price" class="form-control" />
    <span asp-validation-for="Price" class="text-danger"></span>
</div>
```

**Views/Products/Create.cshtml**
```cshtml
@model Product
@{
    ViewData["Title"] = "Add Product";
}
<h2>Add Product</h2>
<form asp-action="Create" method="post" class="col-md-6">
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Save</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Products/Edit.cshtml**
```cshtml
@model Product
@{
    ViewData["Title"] = "Edit Product";
}
<h2>Edit Product</h2>
<form asp-action="Edit" method="post" class="col-md-6">
    <input type="hidden" asp-for="Id" />
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Update</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Products/Delete.cshtml**
```cshtml
@model Product
@{
    ViewData["Title"] = "Delete Product";
}
<h2>Delete Product</h2>
<h5 class="text-danger">Are you sure you want to delete this product?</h5>
<dl class="row">
    <dt class="col-sm-2">Name</dt><dd class="col-sm-10">@Model.Name</dd>
    <dt class="col-sm-2">Price</dt><dd class="col-sm-10">@Model.Price.ToString("N2")</dd>
</dl>
<form asp-action="Delete" asp-route-id="@Model.Id" method="post">
    <button type="submit" class="btn btn-danger">Delete</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

**Default route:** `{controller=Products}/{action=Index}/{id?}`

**Using the Visual Studio scaffolder (what the question literally says):** right-click the **Controllers** folder, choose **Add > New Scaffolded Item > MVC Controller with views, using Entity Framework**, pick **Product** as the model class and **AppDbContext** as the data context, then click Add. Visual Studio generates a controller and views equivalent to the ones above. If you use it, keep the generated files and skip the controller and views I wrote.

**Connection:** the connection string is in `appsettings.json`, read in `Program.cs` by `GetConnectionString("DefaultConnection")` and passed to `UseSqlite`. The `DbContext` is injected into the controller, and `_context.Products.ToListAsync()` retrieves the data.

---

# Question 7: Event Management Application (International Conference)

This matches the `Registration` code you pasted earlier, so I use the project name **AppLab7**.

**Create:** `dotnet new mvc -n AppLab7` then `cd AppLab7`, then complete the **Common setup** (project name `AppLab7`). Note that the context class here is `AppDbContext` in `AppLab7.Data`; if your earlier code used `ApplicationDbContext`, either rename it or use `AppDbContext` everywhere.

**Models/Registration.cs**
```csharp
using System.ComponentModel.DataAnnotations;

namespace AppLab7.Models;

public class Registration : IValidatableObject
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Full name is required.")]
    [StringLength(100)]
    [Display(Name = "Full Name")]
    public string FullName { get; set; } = string.Empty;

    [Required(ErrorMessage = "Email is required.")]
    [EmailAddress(ErrorMessage = "Enter a valid email address.")]
    public string Email { get; set; } = string.Empty;

    [Required(ErrorMessage = "Phone is required.")]
    [RegularExpression(@"^\+?[0-9]{10,13}$", ErrorMessage = "Enter a valid phone number (10 to 13 digits).")]
    public string Phone { get; set; } = string.Empty;

    [Required(ErrorMessage = "Institution is required.")]
    [StringLength(150)]
    public string Institution { get; set; } = string.Empty;

    [Required(ErrorMessage = "Select a participant type.")]
    [Display(Name = "Participant Type")]
    public string ParticipantType { get; set; } = string.Empty;

    [StringLength(250)]
    [Display(Name = "Paper Title")]
    public string? PaperTitle { get; set; }

    [Display(Name = "Registered On")]
    public DateTime RegisteredOn { get; set; }

    // Paper title is compulsory only for presenters
    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
    {
        if (ParticipantType == "Paper Presenter" && string.IsNullOrWhiteSpace(PaperTitle))
        {
            yield return new ValidationResult(
                "Paper title is required for paper presenters.",
                new[] { nameof(PaperTitle) });
        }
    }
}
```

**Data/AppDbContext.cs**
```csharp
using AppLab7.Models;
using Microsoft.EntityFrameworkCore;

namespace AppLab7.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Registration> Registrations => Set<Registration>();
}
```

**Controllers/RegistrationsController.cs**
```csharp
using AppLab7.Data;
using AppLab7.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace AppLab7.Controllers;

public class RegistrationsController : Controller
{
    private readonly AppDbContext _context;

    public RegistrationsController(AppDbContext context)
    {
        _context = context;
    }

    // READ (list)
    public async Task<IActionResult> Index()
    {
        return View(await _context.Registrations.OrderByDescending(r => r.RegisteredOn).ToListAsync());
    }

    // CREATE (online registration)
    public IActionResult Create() => View();

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(
        [Bind("FullName,Email,Phone,Institution,ParticipantType,PaperTitle")] Registration registration)
    {
        if (ModelState.IsValid)
        {
            registration.RegisteredOn = DateTime.Now;
            _context.Add(registration);
            await _context.SaveChangesAsync();

            TempData["Message"] = "Thank you! Your registration has been received.";
            return RedirectToAction(nameof(Index));
        }
        return View(registration);
    }

    // UPDATE
    public async Task<IActionResult> Edit(int? id)
    {
        if (id == null) return NotFound();
        var registration = await _context.Registrations.FindAsync(id);
        if (registration == null) return NotFound();
        return View(registration);
    }

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(int id,
        [Bind("Id,FullName,Email,Phone,Institution,ParticipantType,PaperTitle")] Registration registration)
    {
        if (id != registration.Id) return NotFound();

        if (ModelState.IsValid)
        {
            // Keep the original registration date (the form does not post it)
            var existing = await _context.Registrations.AsNoTracking()
                .FirstOrDefaultAsync(r => r.Id == id);
            if (existing == null) return NotFound();
            registration.RegisteredOn = existing.RegisteredOn;

            _context.Update(registration);
            await _context.SaveChangesAsync();

            TempData["Message"] = "Registration updated.";
            return RedirectToAction(nameof(Index));
        }
        return View(registration);
    }

    // DELETE
    public async Task<IActionResult> Delete(int? id)
    {
        if (id == null) return NotFound();
        var registration = await _context.Registrations.FirstOrDefaultAsync(r => r.Id == id);
        if (registration == null) return NotFound();
        return View(registration);
    }

    [HttpPost, ActionName("Delete"), ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteConfirmed(int id)
    {
        var registration = await _context.Registrations.FindAsync(id);
        if (registration != null)
        {
            _context.Registrations.Remove(registration);
            await _context.SaveChangesAsync();
            TempData["Message"] = "Registration deleted.";
        }
        return RedirectToAction(nameof(Index));
    }
}
```

**Views/Registrations/_Form.cshtml**
```cshtml
@model Registration

<div asp-validation-summary="ModelOnly" class="text-danger"></div>

<div class="mb-3">
    <label asp-for="FullName" class="form-label"></label>
    <input asp-for="FullName" class="form-control" />
    <span asp-validation-for="FullName" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Email" class="form-label"></label>
    <input asp-for="Email" class="form-control" />
    <span asp-validation-for="Email" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Phone" class="form-label"></label>
    <input asp-for="Phone" class="form-control" />
    <span asp-validation-for="Phone" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Institution" class="form-label"></label>
    <input asp-for="Institution" class="form-control" />
    <span asp-validation-for="Institution" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="ParticipantType" class="form-label"></label>
    <select asp-for="ParticipantType" class="form-select">
        <option value="">-- Select --</option>
        <option value="Paper Presenter">Paper Presenter</option>
        <option value="Audience">Audience</option>
    </select>
    <span asp-validation-for="ParticipantType" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="PaperTitle" class="form-label"></label>
    <input asp-for="PaperTitle" class="form-control" />
    <div class="form-text">Required only for paper presenters.</div>
    <span asp-validation-for="PaperTitle" class="text-danger"></span>
</div>
```

**Views/Registrations/Create.cshtml**
```cshtml
@model Registration
@{
    ViewData["Title"] = "Register";
}
<h2>Conference Registration</h2>
<form asp-action="Create" method="post" class="col-md-6">
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Register</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Registrations/Edit.cshtml**
```cshtml
@model Registration
@{
    ViewData["Title"] = "Edit Registration";
}
<h2>Edit Registration</h2>
<form asp-action="Edit" method="post" class="col-md-6">
    <input type="hidden" asp-for="Id" />
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Update</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Registrations/Index.cshtml**
```cshtml
@model IEnumerable<Registration>
@{
    ViewData["Title"] = "Registrations";
}
<h2>Registered Participants</h2>

@if (TempData["Message"] != null)
{
    <div class="alert alert-success">@TempData["Message"]</div>
}

<p><a asp-action="Create" class="btn btn-primary">New Registration</a></p>

<table class="table table-striped">
    <thead>
        <tr>
            <th>Name</th><th>Email</th><th>Phone</th><th>Institution</th>
            <th>Type</th><th>Paper Title</th><th>Registered</th><th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var r in Model)
        {
            <tr>
                <td>@r.FullName</td>
                <td>@r.Email</td>
                <td>@r.Phone</td>
                <td>@r.Institution</td>
                <td>@r.ParticipantType</td>
                <td>@r.PaperTitle</td>
                <td>@r.RegisteredOn.ToString("g")</td>
                <td>
                    <a asp-action="Edit" asp-route-id="@r.Id">Edit</a> |
                    <a asp-action="Delete" asp-route-id="@r.Id">Delete</a>
                </td>
            </tr>
        }
    </tbody>
</table>
```

**Views/Registrations/Delete.cshtml**
```cshtml
@model Registration
@{
    ViewData["Title"] = "Delete Registration";
}
<h2>Delete Registration</h2>
<h5 class="text-danger">Are you sure you want to delete this registration?</h5>
<dl class="row">
    <dt class="col-sm-3">Full Name</dt><dd class="col-sm-9">@Model.FullName</dd>
    <dt class="col-sm-3">Email</dt><dd class="col-sm-9">@Model.Email</dd>
    <dt class="col-sm-3">Participant Type</dt><dd class="col-sm-9">@Model.ParticipantType</dd>
    <dt class="col-sm-3">Paper Title</dt><dd class="col-sm-9">@Model.PaperTitle</dd>
</dl>
<form asp-action="Delete" asp-route-id="@Model.Id" method="post">
    <button type="submit" class="btn btn-danger">Delete</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

**Views/Home/Index.cshtml** (replace the contents with a conference landing page)
```cshtml
@{
    ViewData["Title"] = "International Conference";
}
<div class="text-center py-5">
    <h1 class="display-5">International Conference on Information Technology</h1>
    <p class="lead">Hosted by the University. Register online as a paper presenter or as an audience member.</p>
    <a asp-controller="Registrations" asp-action="Create" class="btn btn-primary btn-lg">Register Now</a>
    <a asp-controller="Registrations" asp-action="Index" class="btn btn-outline-secondary btn-lg">View Participants</a>
</div>
```

**Default route:** leave as `Home/Index`, since the landing page above links to the registration pages.

**How it works:** `[Bind]` excludes `RegisteredOn`, so the server alone sets the date and users cannot post their own. The `IValidatableObject` rule makes the paper title compulsory only when the participant type is "Paper Presenter". On edit, the original registration date is read back from the database so it is preserved.

---

# Question 8: Product Web API

**Create:** `dotnet new webapi --use-controllers -n ProductApi` then `cd ProductApi`

The template adds sample `WeatherForecast` files. You can delete `Controllers/WeatherForecastController.cs` and `WeatherForecast.cs`, but leaving them does no harm.

**Models/Product.cs** (create the `Models` folder)
```csharp
namespace ProductApi.Models;

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

**Controllers/ProductsController.cs**
```csharp
using Microsoft.AspNetCore.Mvc;
using ProductApi.Models;

namespace ProductApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private static readonly List<Product> _products = new()
    {
        new Product { Id = 1, Name = "Notebook",      Price = 3500m },
        new Product { Id = 2, Name = "Ballpoint Pen", Price = 1000m },
        new Product { Id = 3, Name = "Calculator",    Price = 25000m },
        new Product { Id = 4, Name = "Stapler",       Price = 8000m },
        new Product { Id = 5, Name = "Desk Lamp",     Price = 45000m },
        new Product { Id = 6, Name = "USB Flash Drive", Price = 30000m }
    };

    // GET api/products
    [HttpGet]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        return Ok(_products);
    }

    // GET api/products/5
    [HttpGet("{id:int}")]
    public ActionResult<Product> GetById(int id)
    {
        var product = _products.FirstOrDefault(p => p.Id == id);
        if (product == null)
        {
            return NotFound();
        }
        return Ok(product);
    }
}
```

**Program.cs** (replace everything with this)
```csharp
var builder = WebApplication.CreateBuilder(args);

// JSON is the default format; this line also enables XML
builder.Services.AddControllers().AddXmlSerializerFormatters();

var app = builder.Build();

app.MapControllers();

app.Run();
```

**Test it.** Run `dotnet run`, note the port in `Now listening on: http://localhost:xxxx`, then:
- Browser: `http://localhost:xxxx/api/products` (all products, JSON) and `http://localhost:xxxx/api/products/5` (one product).
- JSON from a terminal: `curl http://localhost:xxxx/api/products/5`
- **XML** from a terminal: `curl -H "Accept: application/xml" http://localhost:xxxx/api/products`
- An id that does not exist, such as `/api/products/99`, returns HTTP 404.

**How it works:** `[ApiController]` and `[Route("api/[controller]")]` make `ProductsController` answer at `/api/products`. The format is chosen by content negotiation: clients get JSON unless they send `Accept: application/xml`. To force XML for every response, add `[Produces("application/xml")]` above the controller class.

---

# Question 9: Securing a Web App with ASP.NET Identity

**Create:** `dotnet new mvc -n SecureApp --auth Individual` then `cd SecureApp`

This template already includes ASP.NET Identity (register, login, logout pages) with a SQLite database `app.db` by default.

**Step 1: make registration work without email confirmation.** In `Program.cs` find
```csharp
builder.Services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
```
and change `true` to `false`. (Otherwise a new user must click a confirmation link before logging in, and no real email is sent in development.)

**Step 2: create the Identity database.** Run:
```
dotnet tool install --global dotnet-ef
dotnet ef database update
```
(If the project has no `Data/Migrations` folder, run `dotnet ef migrations add InitialCreate` first.) As a shortcut in development, you can also run the app, register, and click **Apply Migrations** on the error page that appears.

**Step 3: add `[Authorize]` to a controller.** Open `Controllers/HomeController.cs`, add this `using` at the top:
```csharp
using Microsoft.AspNetCore.Authorization;
```
then put `[Authorize]` above the action you want to protect, for example:
```csharp
[Authorize]
public IActionResult Privacy()
{
    return View();
}
```
Putting `[Authorize]` above the whole `HomeController` class protects every action in it, but then the home page also needs a login. Use `[AllowAnonymous]` on any action that must stay public.

**Step 4 (clear demonstration): a protected controller.** Create `Controllers/SecureController.cs`:
```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace SecureApp.Controllers;

[Authorize]
public class SecureController : Controller
{
    public IActionResult Index() => View();
}
```
Create `Views/Secure/Index.cshtml`:
```cshtml
@{
    ViewData["Title"] = "Members Only";
}
<h2>Members Only</h2>
<p>Hello, @User.Identity?.Name. You are logged in, so you can see this page.</p>
```
Add a link in `Views/Shared/_Layout.cshtml`, inside the `<ul class="navbar-nav flex-grow-1">` list next to the existing links:
```cshtml
<li class="nav-item">
    <a class="nav-link text-dark" asp-controller="Secure" asp-action="Index">Members</a>
</li>
```

**Try it:** run the app and click **Members** while logged out. You are redirected to the login page (`/Identity/Account/Login?ReturnUrl=...`). Click **Register**, create an account, then open **Members** again and the page now shows. Logging out locks it again.

---

# Question 10: File Upload and Download

**Create:** `dotnet new mvc -n FileManager` then `cd FileManager`

Files are saved in an `UploadedFiles` folder outside `wwwroot`, so users cannot open them by guessing a URL and every download goes through the controller.

**Models/FileItem.cs**
```csharp
namespace FileManager.Models;

public class FileItem
{
    public string StoredName { get; set; } = string.Empty;
    public string DisplayName { get; set; } = string.Empty;
    public double SizeKb { get; set; }
    public DateTime Uploaded { get; set; }
}
```

**Controllers/FilesController.cs**
```csharp
using FileManager.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.StaticFiles;

namespace FileManager.Controllers;

public class FilesController : Controller
{
    private static readonly string[] AllowedExtensions =
        { ".jpg", ".jpeg", ".png", ".gif", ".pdf", ".doc", ".docx", ".xls", ".xlsx", ".ppt", ".pptx", ".txt", ".csv" };

    private const long MaxBytes = 10 * 1024 * 1024; // 10 MB

    private readonly string _uploadPath;

    public FilesController(IWebHostEnvironment env)
    {
        _uploadPath = Path.Combine(env.ContentRootPath, "UploadedFiles");
        Directory.CreateDirectory(_uploadPath);
    }

    // List uploaded files with download links
    public IActionResult Index()
    {
        var files = Directory.GetFiles(_uploadPath)
            .Select(p => new FileInfo(p))
            .OrderByDescending(f => f.CreationTime)
            .Select(f => new FileItem
            {
                StoredName = f.Name,
                DisplayName = GetDisplayName(f.Name),
                SizeKb = Math.Round(f.Length / 1024.0, 1),
                Uploaded = f.CreationTime
            })
            .ToList();

        return View(files);
    }

    // Upload
    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Upload(IFormFile? file)
    {
        if (file == null || file.Length == 0)
        {
            TempData["Error"] = "Please choose a file to upload.";
            return RedirectToAction(nameof(Index));
        }

        if (file.Length > MaxBytes)
        {
            TempData["Error"] = "File is too large. The maximum size is 10 MB.";
            return RedirectToAction(nameof(Index));
        }

        var original = Path.GetFileName(file.FileName);
        original = string.Concat(original.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c));
        var extension = Path.GetExtension(original).ToLowerInvariant();

        if (!AllowedExtensions.Contains(extension))
        {
            TempData["Error"] = "This file type is not allowed.";
            return RedirectToAction(nameof(Index));
        }

        // A GUID prefix prevents two files with the same name from overwriting each other
        var storedName = $"{Guid.NewGuid():N}_{original}";
        var fullPath = Path.Combine(_uploadPath, storedName);

        await using (var stream = new FileStream(fullPath, FileMode.Create))
        {
            await file.CopyToAsync(stream);
        }

        TempData["Message"] = $"'{original}' was uploaded successfully.";
        return RedirectToAction(nameof(Index));
    }

    // Download
    public IActionResult Download(string name)
    {
        if (string.IsNullOrWhiteSpace(name)) return NotFound();

        var safeName = Path.GetFileName(name);   // blocks paths such as ..\..\secret.txt
        var fullPath = Path.Combine(_uploadPath, safeName);

        if (!System.IO.File.Exists(fullPath)) return NotFound();

        if (!new FileExtensionContentTypeProvider().TryGetContentType(safeName, out var contentType))
        {
            contentType = "application/octet-stream";
        }

        return PhysicalFile(fullPath, contentType, GetDisplayName(safeName));
    }

    private static string GetDisplayName(string storedName)
    {
        var index = storedName.IndexOf('_');
        return index >= 0 ? storedName[(index + 1)..] : storedName;
    }
}
```

**Views/Files/Index.cshtml**
```cshtml
@model List<FileItem>
@{
    ViewData["Title"] = "Files";
}

<h2>File Upload and Download</h2>

@if (TempData["Message"] != null)
{
    <div class="alert alert-success">@TempData["Message"]</div>
}
@if (TempData["Error"] != null)
{
    <div class="alert alert-danger">@TempData["Error"]</div>
}

<form asp-action="Upload" method="post" enctype="multipart/form-data" class="row g-2 mb-4">
    <div class="col-md-6">
        <input type="file" name="file" class="form-control" required />
    </div>
    <div class="col-auto">
        <button type="submit" class="btn btn-primary">Upload</button>
    </div>
    <div class="form-text">Allowed: images, PDF, Office documents, TXT, CSV. Maximum 10 MB.</div>
</form>

<h4>Uploaded files</h4>
@if (!Model.Any())
{
    <p class="text-muted">No files uploaded yet.</p>
}
else
{
    <table class="table table-striped">
        <thead>
            <tr><th>File name</th><th>Size (KB)</th><th>Uploaded</th><th></th></tr>
        </thead>
        <tbody>
            @foreach (var f in Model)
            {
                <tr>
                    <td>@f.DisplayName</td>
                    <td>@f.SizeKb</td>
                    <td>@f.Uploaded.ToString("g")</td>
                    <td><a asp-action="Download" asp-route-name="@f.StoredName" class="btn btn-sm btn-outline-success">Download</a></td>
                </tr>
            }
        </tbody>
    </table>
}
```

**Default route:** `{controller=Files}/{action=Index}/{id?}`

**How it works:** the form must have `enctype="multipart/form-data"` or the file is never sent. The input's `name="file"` matches the `IFormFile file` parameter, so MVC binds it. The controller checks size and extension, writes the file with a unique name, and the download action streams it back with `PhysicalFile`. Cloud storage (for example Azure Blob Storage) would replace the `FileStream` block with an upload call; saving to the server satisfies the question.

---

# Question 11: Automobile Management Application

**Create:** `dotnet new mvc -n AutoManager` then `cd AutoManager`, then complete the **Common setup** (project name `AutoManager`).

**Models/Automobile.cs**
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace AutoManager.Models;

public class Automobile
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Make is required.")]
    [StringLength(50)]
    public string Make { get; set; } = string.Empty;

    [Required(ErrorMessage = "Model is required.")]
    [StringLength(50)]
    [Display(Name = "Model")]
    public string ModelName { get; set; } = string.Empty;

    [Required(ErrorMessage = "Year is required.")]
    [Range(1950, 2100, ErrorMessage = "Year must be between 1950 and 2100.")]
    public int? Year { get; set; }

    [Required(ErrorMessage = "Color is required.")]
    [StringLength(30)]
    public string Color { get; set; } = string.Empty;

    [Required(ErrorMessage = "Select a fuel type.")]
    [Display(Name = "Fuel Type")]
    public string FuelType { get; set; } = string.Empty;

    [Required(ErrorMessage = "Price is required.")]
    [Range(1, 10000000000, ErrorMessage = "Price must be greater than 0.")]
    [Column(TypeName = "decimal(18,2)")]
    public decimal? Price { get; set; }

    [Required(ErrorMessage = "Mileage is required.")]
    [Range(0, 2000000, ErrorMessage = "Mileage must be between 0 and 2,000,000.")]
    [Display(Name = "Mileage (km)")]
    public int? Mileage { get; set; }

    [Display(Name = "Available for sale")]
    public bool IsAvailable { get; set; } = true;
}
```

**Data/AppDbContext.cs**
```csharp
using AutoManager.Models;
using Microsoft.EntityFrameworkCore;

namespace AutoManager.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Automobile> Automobiles => Set<Automobile>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Automobile>().HasData(
            new Automobile { Id = 1, Make = "Toyota", ModelName = "Corolla", Year = 2018, Color = "Silver",
                             FuelType = "Petrol", Price = 28000000m, Mileage = 92000, IsAvailable = true },
            new Automobile { Id = 2, Make = "Subaru", ModelName = "Forester", Year = 2016, Color = "Blue",
                             FuelType = "Petrol", Price = 41000000m, Mileage = 120000, IsAvailable = true }
        );
    }
}
```

**Controllers/AutomobilesController.cs**
```csharp
using AutoManager.Data;
using AutoManager.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace AutoManager.Controllers;

public class AutomobilesController : Controller
{
    private const string BindFields = "Id,Make,ModelName,Year,Color,FuelType,Price,Mileage,IsAvailable";

    private readonly AppDbContext _context;

    public AutomobilesController(AppDbContext context)
    {
        _context = context;
    }

    // READ with optional search by make or model
    public async Task<IActionResult> Index(string? search)
    {
        var query = _context.Automobiles.AsQueryable();

        if (!string.IsNullOrWhiteSpace(search))
        {
            query = query.Where(a => a.Make.Contains(search) || a.ModelName.Contains(search));
        }

        ViewData["Search"] = search;
        return View(await query.OrderBy(a => a.Make).ThenBy(a => a.ModelName).ToListAsync());
    }

    public IActionResult Create() => View(new Automobile());

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(
        [Bind("Make,ModelName,Year,Color,FuelType,Price,Mileage,IsAvailable")] Automobile automobile)
    {
        if (ModelState.IsValid)
        {
            _context.Add(automobile);
            await _context.SaveChangesAsync();
            TempData["Message"] = "Automobile added.";
            return RedirectToAction(nameof(Index));
        }
        return View(automobile);
    }

    public async Task<IActionResult> Edit(int? id)
    {
        if (id == null) return NotFound();
        var automobile = await _context.Automobiles.FindAsync(id);
        if (automobile == null) return NotFound();
        return View(automobile);
    }

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(int id,
        [Bind("Id,Make,ModelName,Year,Color,FuelType,Price,Mileage,IsAvailable")] Automobile automobile)
    {
        if (id != automobile.Id) return NotFound();

        if (ModelState.IsValid)
        {
            try
            {
                _context.Update(automobile);
                await _context.SaveChangesAsync();
            }
            catch (DbUpdateConcurrencyException)
            {
                if (!await _context.Automobiles.AnyAsync(a => a.Id == automobile.Id)) return NotFound();
                throw;
            }
            TempData["Message"] = "Automobile updated.";
            return RedirectToAction(nameof(Index));
        }
        return View(automobile);
    }

    public async Task<IActionResult> Delete(int? id)
    {
        if (id == null) return NotFound();
        var automobile = await _context.Automobiles.FirstOrDefaultAsync(a => a.Id == id);
        if (automobile == null) return NotFound();
        return View(automobile);
    }

    [HttpPost, ActionName("Delete"), ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteConfirmed(int id)
    {
        var automobile = await _context.Automobiles.FindAsync(id);
        if (automobile != null)
        {
            _context.Automobiles.Remove(automobile);
            await _context.SaveChangesAsync();
            TempData["Message"] = "Automobile deleted.";
        }
        return RedirectToAction(nameof(Index));
    }
}
```
(You can delete the unused `BindFields` constant line; it is harmless.)

**Views/Automobiles/Index.cshtml**
```cshtml
@model IEnumerable<Automobile>
@{
    ViewData["Title"] = "Automobiles";
}

<h2>Automobile Inventory</h2>

@if (TempData["Message"] != null)
{
    <div class="alert alert-success">@TempData["Message"]</div>
}

<div class="d-flex justify-content-between mb-3">
    <a asp-action="Create" class="btn btn-primary">Add Automobile</a>

    <form asp-action="Index" method="get" class="d-flex gap-2">
        <input name="search" value="@ViewData["Search"]" class="form-control" placeholder="Search make or model" />
        <button type="submit" class="btn btn-outline-secondary">Search</button>
        <a asp-action="Index" class="btn btn-outline-secondary">Clear</a>
    </form>
</div>

<table class="table table-striped">
    <thead>
        <tr>
            <th>Make</th><th>Model</th><th>Year</th><th>Color</th><th>Fuel</th>
            <th>Price</th><th>Mileage</th><th>Available</th><th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var a in Model)
        {
            <tr>
                <td>@a.Make</td>
                <td>@a.ModelName</td>
                <td>@a.Year</td>
                <td>@a.Color</td>
                <td>@a.FuelType</td>
                <td>@a.Price?.ToString("N0")</td>
                <td>@a.Mileage?.ToString("N0") km</td>
                <td>@(a.IsAvailable ? "Yes" : "No")</td>
                <td>
                    <a asp-action="Edit" asp-route-id="@a.Id">Edit</a> |
                    <a asp-action="Delete" asp-route-id="@a.Id">Delete</a>
                </td>
            </tr>
        }
    </tbody>
</table>
```

**Views/Automobiles/_Form.cshtml**
```cshtml
@model Automobile

<div asp-validation-summary="ModelOnly" class="text-danger"></div>

<div class="mb-3">
    <label asp-for="Make" class="form-label"></label>
    <input asp-for="Make" class="form-control" />
    <span asp-validation-for="Make" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="ModelName" class="form-label"></label>
    <input asp-for="ModelName" class="form-control" />
    <span asp-validation-for="ModelName" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Year" class="form-label"></label>
    <input asp-for="Year" class="form-control" />
    <span asp-validation-for="Year" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Color" class="form-label"></label>
    <input asp-for="Color" class="form-control" />
    <span asp-validation-for="Color" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="FuelType" class="form-label"></label>
    <select asp-for="FuelType" class="form-select">
        <option value="">-- Select --</option>
        <option value="Petrol">Petrol</option>
        <option value="Diesel">Diesel</option>
        <option value="Hybrid">Hybrid</option>
        <option value="Electric">Electric</option>
    </select>
    <span asp-validation-for="FuelType" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Price" class="form-label"></label>
    <input asp-for="Price" class="form-control" />
    <span asp-validation-for="Price" class="text-danger"></span>
</div>
<div class="mb-3">
    <label asp-for="Mileage" class="form-label"></label>
    <input asp-for="Mileage" class="form-control" />
    <span asp-validation-for="Mileage" class="text-danger"></span>
</div>
<div class="form-check mb-3">
    <input asp-for="IsAvailable" class="form-check-input" />
    <label asp-for="IsAvailable" class="form-check-label"></label>
</div>
```

**Views/Automobiles/Create.cshtml**
```cshtml
@model Automobile
@{
    ViewData["Title"] = "Add Automobile";
}
<h2>Add Automobile</h2>
<form asp-action="Create" method="post" class="col-md-6">
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Save</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Automobiles/Edit.cshtml**
```cshtml
@model Automobile
@{
    ViewData["Title"] = "Edit Automobile";
}
<h2>Edit Automobile</h2>
<form asp-action="Edit" method="post" class="col-md-6">
    <input type="hidden" asp-for="Id" />
    <partial name="_Form" />
    <button type="submit" class="btn btn-success">Update</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

**Views/Automobiles/Delete.cshtml**
```cshtml
@model Automobile
@{
    ViewData["Title"] = "Delete Automobile";
}
<h2>Delete Automobile</h2>
<h5 class="text-danger">Are you sure you want to delete this automobile?</h5>
<dl class="row">
    <dt class="col-sm-3">Make</dt><dd class="col-sm-9">@Model.Make</dd>
    <dt class="col-sm-3">Model</dt><dd class="col-sm-9">@Model.ModelName</dd>
    <dt class="col-sm-3">Year</dt><dd class="col-sm-9">@Model.Year</dd>
    <dt class="col-sm-3">Color</dt><dd class="col-sm-9">@Model.Color</dd>
</dl>
<form asp-action="Delete" asp-route-id="@Model.Id" method="post">
    <button type="submit" class="btn btn-danger">Delete</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

**Default route:** `{controller=Automobiles}/{action=Index}/{id?}`

**How it works:** the `Automobile` entity is mapped to a table by EF Core, with seed rows so the list is not empty on first run. The index action builds a query step by step (`AsQueryable`, optional `Where` for the search box, then ordering) and EF Core turns it into one SQL statement. The model property is named `ModelName` (shown as "Model") because a property literally called `Model` would be confusing inside Razor views, where `Model` already means the page's model.

---

# Troubleshooting

| Problem | Cause and fix |
|---|---|
| `The type or namespace name 'X' could not be found` | The project name and the namespace in the files do not match. Change the namespaces and `using` lines to your project name. |
| `NU1202: package is not compatible with net8.0` | The EF package version is newer than your SDK. Re-run `dotnet add package ... --version 8.*` using your SDK's major version. |
| `SQLite Error 1: 'no such table'` or `no such column` after you changed a model | `EnsureCreated` only builds a database that does not exist. Stop the app, delete `app.db` from the project folder, and run again. |
| Page shows 404 at `/` | The default route in `Program.cs` was not changed to the controller named in that question. |
| No client-side validation messages | The `@section Scripts { <partial name="_ValidationScriptsPartial" /> }` block is missing from that view. The server still validates, so errors appear after submit. |
| Q2 images do not show | The SVG files must be in `wwwroot/images/` with exactly those names. Stop and re-run the app after adding them. |
| Q9 login says the account needs confirmation | Step 1 of Question 9 (`RequireConfirmedAccount = false`) was skipped. |
| Q10 upload fails with a validation or 400 error | The form is missing `enctype="multipart/form-data"`, or the input is not named `file`. |

If any file gives an error not listed here, send me the full error text and the file name and I will fix it.
