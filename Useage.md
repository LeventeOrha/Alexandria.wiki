```
Welcome to Alexandria!
1) Search a new book
2) List a shelf
3) Search in my library
4) Talk with the librarian
5) Settings
6) Exit

What should we do today?
```

# Searching a new book

When you want to search for a new book online (which is not in your library), use option 1. 
1. Either accept the current search language (based on the program's language), or change it (available: hu, en)
2. Add the title
3. Add the author
4. Pick the book you need - make sure you pick the right one with the right image, as that cover will be stored in your library.
5. Type the shelf you want to put your book on (create a new or use an existing one, it is case-sensitive)
6. If you want, add starting and ending dates.

# List a shelf

If you want to see what books you have on a specific shelf. 

1. Write in the name of the shelf you want to use
    - You may use "All" or "Mind" to list out all books on all shelves
    - Or leave it empty, to see available shelves
2. Pick your book you want to see the details of (or press Enter to return to the main menu)
3. Continue reading at [Modify a book](#modify-a-book)

# Search in my library

When you want to do a specific search, either for an author, a title, a shelf, or a category, use this option (only searching in the existing libary)

1. Type the name of the four options down (you are able to search by publishing date (`date`), starting date (`start`), ending date (`end`) or cover image link (`img`), but those are kind of unrealistic...)
2. Type the value you want to search for (or leave empty to list all books)
3. Pick your book you want to see the details of (or press Enter to return to the main menu)
4. Continue reading at [Modify a book](#modify-a-book)

# Talk with the librarian

This option lets you have an AI chat, which is able to modify your database in any necessary way (adding, deleting or modifying). If necessary, use the command `/help` to get help about the available commands.
```
Help requested. Here are the commands you may use:
- /help - Display current guide
- /exit - End chat and close AI assistant
- /save <filename> - Save conversation to <filename>
```
You may otherwise use the chat as a normal AI assistant.

# Settings

If you want to change some of the settings, you can do it here, or import/export your library.

```
The following settings could be changed:
1) Language (en)
2) Gemini model (gemini-3.5-flash)
3) Switch to graphical interface
4) Export library
5) Import library

Which one do you want to change?
```
1. You can change the language of the program, currently available in en, hu
2. You may change the Gemini model (check the guide for available models)
3. Switch to a graphical user inteface (not implemented yet!)
4. Export your library either in CSV or YAML format
5. Import your library from CSV file

Please note that changing any settings also requires a restart of the program - switching a language for example will not happen until you restart the app.

# Exit

Every modification saved, the program exits.

# Modify a book

When you look at the details of a book, you will see these information:

title, author, image (link), abstract, categories, shelves this book is on, starting and ending dates

You may change any of the following: title, author, image link, categories, publish date, categories, shelves, starting and ending date, with using the option "m" (for modify).
1. Write the name of the property you want to change
2. Write the new value you want to change it to
    - If you picked "shelf" or "category", you may write several new properties there, separated by a comma.
    - All existing attributes will be overwritten.

Or, if you want, you can delete a book from your database, by using the option "d". You will be prompted if you really want to delete it or not.
