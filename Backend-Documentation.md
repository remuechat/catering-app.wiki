This serves as our backend documentation! It's written in ASP.NET Core, which means you don't have to import functions anymore. Instead, you interact with it in HTTP requests, which makes integration from the frontend side seamless. To cut it short, here are the 

### How does our project work?
In general, it's a CRUD (create, read, update, and delete) multi-platform application for food catering businesses. The businesses use the MAUI Application (frontend) and send request to our ASP.NET Core API (backend). This API (or, Application Programming Interface) acts as the middleman of the application. It executes business logic and database processes, as well as establishes the flow of data between them. APIs are important in keeping the application secure, while also keeping a discrete separation of concerns between what the user can interact versus the data that they consume. 

In other words, it looks like this:
.NET MAUI <-> ASP.NET Core API <-> MS SQL & Business Logic

### How do I develop using this tech stack?
Well, it's two things you need to keep in mind. (1) Using Domain classes to shape your input and output; and, (2) Interacting with the API for MS SQL Interaction.

(1) Let's start with dealing with the domain classes first. As you can see, we have the following directories in our project solution:
* IMS.Application -> which is the frontend of the application; the thing that the user can interact with  and see;
* IMS.Domain -> which contains the classes that shapes the data models of the application (which both frontend and backend can use);
* IMS.Services -> which contains the backend, as well as the part of the app that facilitates the transfer of data between the frontend and the backend

You need to use the CLASSES and ENUMS from IMS.Domain to shape your interactions. For example, if you want the user to create a Meal object (see documentation), then with the data model below:
`    public class Meal`
    `{`
        `[Key]`
        `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]`
        `public int MealId { get; set; }`

        `[Required]`
        `[StringLength(100)]`
        `public string MealName { get; set; } = string.Empty;`

        `public string? Description { get; set; }`

        `public decimal MealPrice { get; set; }`

        `public MealCategory MealCategory { get; set; }`

        `public int StockQuantity { get; set; }`

        `[Required]`
        `[DatabaseGenerated(DatabaseGeneratedOption.Computed)]`
        `public DateTime CreatedDate { get; set; }`

        `[Required]`
        `public string CreatedByUserId { get; set; } = string.Empty;`

        `public int MinOrderQuantity { get; set; } = 1;`
        `public float ServesNumberOfPeople { get; set;  } = 1.0f;`

        `public int CaloriesPerServing { get; set; }`
        `public virtual ICollection<DietaryCategory> DietaryCategoryType { get; set; } = `
            `new List<DietaryCategory>();`
        
        `// THIS SHOULD HAVE AN IMAGE! `
    `}`

You need to use the class above to explain the kind of data you want to send. In other words, aside from MealID & CreatedDate (which is generated from the database itself), you would have to send Meal Name, Description, Meal Price, Meal Category, StockQuantity, Created By User ID, MinOrderQuantity, ServesNumberOfPeople, CaloriesPerServing and DietaryCategoryType to the backend. Likewise, you would use the same exact classes to interact with it when you receive the data from the backend. IMPORT the classes into the application and enjoy the convenience!

(2) We've now covered how to use the classes. But how do I actually interact with data from the backend?