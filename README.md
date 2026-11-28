Practical 1: User Registration Form
Aim: To build an ASP.NET Core MVC application that accepts a user registration (Name, Password, Confirm Password, Age, Email ID, User ID) and validates it: every field is compulsory, the passwords must match, age must be 21 to 30, the email must be valid, and the User ID must be 7 to 20 characters with at least one uppercase letter and one digit.
Source code
Models/RegisterViewModel.cs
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

Controllers/AccountController.cs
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

Views/Account/Register.cshtml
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

Views/Account/Success.cshtml
    @{
        ViewData["Title"] = "Success";
    }
    <div class="alert alert-success mt-3">
        Registration successful. Welcome, @TempData["Name"]!
    </div>
    <a asp-action="Register" class="btn btn-secondary">Register another user</a>


Result: The application rejects invalid input with clear messages and accepts a registration that satisfies all the rules.
Practical 2: Item Selection and Cost Calculator
Aim: To build an application in which the user can add items to a list box, see the image of the selected item, view its unit price, enter a quantity and obtain the total cost when Calculate is clicked.
Source code
Models/ShopItem.cs
    namespace CostCalculator.Models;
    
    public class ShopItem
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public int Price { get; set; }
        public string Image { get; set; } = "~/images/placeholder.svg";
    }

Controllers/ShopController.cs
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

wwwroot/images/apple.svg
    <svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><circle cx="75" cy="88" r="50" fill="#e53935"/><rect x="72" y="22" width="6" height="26" fill="#5d4037"/><ellipse cx="97" cy="32" rx="18" ry="9" fill="#43a047"/></svg>

wwwroot/images/orange.svg
    <svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><circle cx="75" cy="80" r="52" fill="#fb8c00"/><ellipse cx="75" cy="30" rx="14" ry="7" fill="#43a047"/></svg>

wwwroot/images/banana.svg
    <svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><path d="M25 45 Q75 150 130 50 Q85 105 25 45Z" fill="#fdd835" stroke="#f9a825" stroke-width="3"/></svg>

wwwroot/images/placeholder.svg
    <svg xmlns="http://www.w3.org/2000/svg" width="150" height="150" viewBox="0 0 150 150"><rect width="150" height="150" fill="#e0e0e0"/><text x="75" y="88" font-size="48" text-anchor="middle" fill="#9e9e9e">?</text></svg>

Views/Shop/Index.cshtml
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



Result: Selecting an item shows its price and image, new items can be added at run time, and the total cost appears immediately after Calculate is clicked.
Practical 3: Customer Feedback Form
Aim: To create a feedback page with Customer ID, Customer Name, Email Address, Mobile Number and a multiline Comment, and a Submit button that processes the data.
Source code
Models/Feedback.cs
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

Controllers/FeedbackController.cs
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

Views/Feedback/Create.cshtml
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

Views/Feedback/ThankYou.cshtml
    @{
        ViewData["Title"] = "Thank you";
    }
    <div class="alert alert-success mt-3">Thank you! Your feedback has been submitted.</div>
    <a asp-action="Create" class="btn btn-secondary">Submit another</a>
    <a asp-action="All" class="btn btn-outline-primary">View all feedback</a>

Views/Feedback/All.cshtml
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



Practical 4: HTML Helpers Demonstration
Aim: To demonstrate the HTML Helpers TextBox, TextArea, Password, HiddenField, CheckBox, RadioButton, DropDownList, ListBox, DisplayName and Editor in a single form.
Concepts used: HTML Helpers (strongly typed), SelectListItem, ViewBag, Html.BeginForm.
Source code
Models/HelperDemoModel.cs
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

Controllers/DemoController.cs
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

Views/Demo/Index.cshtml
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

Views/Demo/Result.cshtml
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


Practical 5: Book CRUD Application
Aim: To build a complete Create, Read, Update and Delete application for a Book (Id, Title, Author, Year) with validation applied before any database operation.
Concepts used: Entity Framework Core, DbContext, data annotations, CRUD actions, Razor partial views.
Source code
Models/Book.cs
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

Data/AppDbContext.cs
   using BookCrud.Models;
   using Microsoft.EntityFrameworkCore;
   
   namespace BookCrud.Data;
   
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    
       public DbSet<Book> Books => Set<Book>();
   }

Controllers/BooksController.cs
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

Views/Books/Index.cshtml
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

Views/Books/_Form.cshtml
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

Views/Books/Create.cshtml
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

Views/Books/Edit.cshtml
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

Views/Books/Details.cshtml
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

Views/Books/Delete.cshtml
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

Practical 6: Entity Framework Product Application
Aim: To demonstrate Entity Framework by creating a Product model (Id, Name, Price), a controller with views using Entity Framework, and a database connection that retrieves the data.
Concepts used: Code-first approach, DbContext, connection string, seed data, scaffolding.
Source code
Models/Product.cs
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

Data/AppDbContext.cs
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

Controllers/ProductsController.cs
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

Views/Products/Index.cshtml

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

Views/Products/_Form.cshtml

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

Views/Products/Create.cshtml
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

Views/Products/Edit.cshtml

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

Views/Products/Delete.cshtml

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


Practical 7: Event Management Application

appsettings.json  (SQL Server connection string)
    {
      "ConnectionStrings": {
        "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=AppLab7Db;Trusted_Connection=True"
      },
      "Logging": {
        "LogLevel": {
          "Default": "Information",
          "Microsoft.AspNetCore": "Warning"
        }
     },
     "AllowedHosts": "*"
   }

Models/Registration.cs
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

Data/AppDbContext.cs
    using AppLab7.Models;
    using Microsoft.EntityFrameworkCore;
    
    namespace AppLab7.Data;
    
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    
       public DbSet<Registration> Registrations => Set<Registration>();
   }

Controllers/RegistrationsController.cs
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

Views/Registrations/_Form.cshtml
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

Views/Registrations/Create.cshtml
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

Views/Registrations/Edit.cshtml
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

Views/Registrations/Index.cshtml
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

Views/Registrations/Delete.cshtml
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

Views/Home/Index.cshtml
    @{
        ViewData["Title"] = "International Conference";
    }
    <div class="text-center py-5">
        <h1 class="display-5">International Conference on Information Technology</h1>
        <p class="lead">Hosted by the University. Register online as a paper presenter or as an audience member.</p>
        <a asp-controller="Registrations" asp-action="Create" class="btn btn-primary btn-lg">Register Now</a>
        <a asp-controller="Registrations" asp-action="Index" class="btn btn-outline-secondary btn-lg">View Participants</a>
    </div>



