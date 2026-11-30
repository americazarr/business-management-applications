# Original source excerpts

Selected excerpts from the original C# applications, with indentation normalized where needed. Configuration, database credentials and stored data are excluded. These fragments are not standalone applications.

## Inventory & Shopping List Management

Collaborative project with Paola.

### Inventory.cs

~~~csharp
public class Inventory
{
    [Key]
    public int      Id                 { get; set; }
    [DisplayName("Item")]
    public string   ItemName           { get; set; }
    [DisplayName("Amount")]
    public Double   Amount             { get; set; }
    [DisplayName("Unit of Measurement")]
    public string   UOM                { get; set; }
    [DisplayName("Category")]
    public string   Category           { get; set; }
    [DisplayName("Expired Date")]
    public DateOnly ExpiredDate        { get; set; }
}
~~~

### ShoppingList.cs

~~~csharp
public class ShoppingList
{
    [Key]
    public int Id { get; set; }
    [DisplayName("Item")]
    public string ItemName { get; set; }
    [DisplayName("Amount")]
    public Double Amount { get; set; }
    [DisplayName("Unit of Measurement")]
    public string UOM { get; set; }
    [DisplayName("Category")]
    public string Category { get; set; }
}
~~~

### ViewInventoryController.cs — record listing

~~~csharp
public IActionResult Index()
{
    var inventories = _db.Inventories.ToList();
    return View(inventories);
}
~~~

## Waitlist Management

Individual project.

### Waitlist.cs

~~~csharp
public class Waitlist
{
    public int      Id                          { get; set; }
    public          DateTime Date               { get; set; }
    public string   Name_of_Child               { get; set; }
    public          DateTime Application_Date   { get; set; }
}
~~~

### WaitlistController.cs — record listing

~~~csharp
public IActionResult Index()
{
    var waitLists = _db.Waitlists.ToList();
    return View(waitLists);
}
~~~

## Price List Management

Individual project.

### PriceList.cs

~~~csharp
public class PriceList
{
    public int      Id            { get; set; }
    public string   ItemName      { get; set; }
    public string   UOM           { get; set; }
    public Double   Amount        { get; set; }
}
~~~

### PriceListController.cs — record creation logic

~~~csharp
if (ModelState.IsValid)
{
    _db.PriceLists.Add(obj);
    _db.SaveChanges();

    return RedirectToAction("Index");
}
return View(obj);
~~~

[Return to portfolio overview](README.md)
