Hi, there! This contains a detailed explanation of our application stack. If you feel lost, feel free to consult with LLMs such as ChatGPT, Deepseek or Gemini to have you a productivity boost in our app project. This is how our stack looks like in general:

<img width="509" height="626" alt="image" src="https://github.com/user-attachments/assets/52021d54-332c-44c0-858c-298d02d86325" />

Let's start to talk about the backend first. Our backend has two layers: ASP.NET (API) and MS SQL (Dabatase). MS SQL is where we store data (hence, database). Meanwhile, API is the middleman that interacts with MS SQL so that it's not directly exposed to the outside world. It both transmits and receives data from and to the client and the database, and enforces security rules that avoid abuse or hacking that occurs in this transaction. One of these rules is RBAC (rules-based access control) that prohibits the access of sensitive data from non-authorized users from the server level, which means EVEN IF our frontend is compromised, hackers CANNOT access our database because WE control the access through the API.

<img width="680" height="767" alt="image" src="https://github.com/user-attachments/assets/3889c74a-4a11-4afa-9326-624691544991" />

Our API uses both entities and DTOs to manage this transaction. Entities (through the Entity Framework) defines the interaction 