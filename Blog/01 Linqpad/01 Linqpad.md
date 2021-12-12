# Linqpad - the virtual scratchpad you never knew you wanted (until now)

There are two main ways to leverage linqpad:
- scripting in your favourite language (C#/F#/VB.NET)
- easy database querying, edits and data analytics

## Scripting with linqpad

It's all about the Dump()


## Data analytics with linqpad

Typical DB workflow with linqpad starts with adding a new DB connection. Based on the connection a LinqToSql DB context is generated. This context is then used for querying of the database the same manner as it would be used in any .NET application. Another option is to load a typed Entity Framework DataContext from an existing dll. 

There is a myriad of other officially supported DB drivers (Oracle, PostgreSQL, mysql, MariaDB, Azure table storage, MongoDB, SAP HANA and more).

This makes linqpad a mighty tool when working with a database with an unfamiliar query syntax. For me, it's a life saver when I'm forced to work with oracle databases.

Querying using LINQ is not only more convenient but also almost friction-free because of a rock-solid intellisense thanks to the typed data condtext. Most SQL IDEs offer at least some sort of intellisense, but it pales in comparison to the linqpad one.

Navigation properties

results editing

results export



## Other handy not-so-known features

password input

reading from stdin

Progressbar

csv exports

Rendering WPF and winforms controls

Charting

## Final thoughts

At the time of writing this article, Christmas is just around the corner. So in the words of the immortal Mariah Carey, all you want for Christmas is a linqpad license.vI'm sure that Santa or your IT department will provide you with one.

## Resources
- [Official site](https://www.linqpad.net/)
- Summary of less known linqpad features on [StackOverflow](https://stackoverflow.com/questions/3555317/linqpad-extension-methods) by the author