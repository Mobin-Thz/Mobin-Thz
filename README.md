# Mobin Taherzadeh

<img align="right" width="20%" src="./caffeinated-skeleton.png" alt="My hooded skeleton debugging code in lime-green terminal glasses">

**.NET Backend Developer** &nbsp; · &nbsp; Computer Science at IUST

<p>
  <a href="https://www.linkedin.com/in/mobin-taherzadeh-a7ba801bb/"><img height="24" alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square"></a>
  &nbsp;
  <a href="mailto:mobintaherzadeh@gmail.com"><img height="24" alt="Email" src="https://img.shields.io/badge/Email-424A60?style=flat-square&logo=gmail&logoColor=white"></a>
  &nbsp;
  <a href="https://t.me/mobin_thz"><img height="24" alt="Telegram" src="https://img.shields.io/badge/Telegram-168ACD?style=flat-square&logo=telegram&logoColor=white"></a>
</p>

Hey, I’m Mobin 👋 I build web APIs with C# and ASP.NET Core. I’m especially interested in what happens when a request goes sideways.

<br clear="right">

> ☕ **One coffee, two requests.** You order a coffee, the server saves the order, and your connection drops before you get a confirmation. You tap “Order” again. How does the API know you’re retrying and don’t actually want a second coffee?

<details>
  <summary>How I’d handle the retry</summary>

I’d give each order an **idempotency key**. The app reuses the key when it retries and generates a new one when you order another coffee. On the server, I’d save the key with the order and enforce uniqueness per customer in the database. Even if both requests arrive together, only one order can be created.

</details>

### What I work on

- **Backend architecture** · I build layered applications and keep business rules separate from HTTP and database code so I can test them independently.
- **Data and caching** · I work with relational databases, document stores, and Redis. I’m interested in what can safely come from a cache and what needs a fresh read.
- **Linux and hardware** · I use Docker to package applications and work with Linux and Raspberry Pi. I’m curious about how services behave when memory and CPU are limited.

### 🔥 GitHub activity

<p align="center">
  <img width="50%" src="https://streak-stats.demolab.com/?user=Mobin-Thz&theme=tokyonight&hide_border=true&background=161922&ring=B2F43C&fire=B2F43C&currStreakLabel=B2F43C&sideLabels=F5EEDF&currStreakNum=F5EEDF&sideNums=F5EEDF&dates=B7BCCA" alt="Total contributions, current streak, and longest streak">
  <img width="47.5%" src="https://github-readme-stats.vercel.app/api?username=Mobin-Thz&show_icons=true&theme=tokyonight&hide_border=true&hide_rank=true&include_all_commits=true&custom_title=GitHub%20Stats&card_width=470&bg_color=161922&title_color=B2F43C&icon_color=B2F43C&text_color=F5EEDF" alt="GitHub commits, pull requests, issues, stars, and contributions">
</p>

### My toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,mongodb,redis,docker,linux,raspberrypi,git,postman&theme=dark" alt="C#, .NET, PostgreSQL, MongoDB, Redis, Docker, Linux, Raspberry Pi, Git, and Postman">
</p>

<details>
  <summary>More tools and topics I’m exploring</summary>

- **Data access** · SQL Server and Entity Framework Core
- **API documentation and logging** · Swagger and Serilog
- **Currently studying** · Design patterns, SOLID principles, asynchronous programming, and when to use CQRS

</details>
