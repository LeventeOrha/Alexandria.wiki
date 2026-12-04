At first run, it will not be able to find the API keys, so you need to add them. When prompted to do so, select `y`, and then paste first your Google Books API key (then press Enter), then your Gemini API key. 

```
No API key file found. Do you want to create a new one? (y/n) y
Paste here Google Books API key: *******************
Paste here Gemini API key: *******************
Welcome to Alexandria!
1) Search a new book
2) List a shelf
3) Search in my library
4) Talk with the librarian
5) Settings
6) Exit

What should we do today?
```

Now, your library is empty, so you need to start by adding a new book, by selecting option 1.

The system will automatically default to the default language at search as well. You may change it now, but that will only affect the current search. (Available languages: hu, en)

Now, add the title of the book - e.g. "1984", and then the author: "George Orwell", and press Enter to search.
```
What should we do today? 1
Defaulting to language 'en'. Is that fine? (y/n)
Title: 1984
Author: George Orwell
1) Nineteen Eighty-Four - ['George Orwell'] (1977) - http://books.google.com/books/content?id=4HQcMQAACAAJ&printsec=frontcover&img=1&zoom=1&source=gbs_api
2) 1984 - ['George Orwell'] (2020-03-15) - http://books.google.com/books/content?id=Dgv0DwAAQBAJ&printsec=frontcover&img=1&zoom=1&edge=curl&source=gbs_api
3) 1984 George Orwell - Large Print Edition - ['George Orwell'] (2017-02-15) - http://books.google.com/books/content?id=T0xmAQAACAAJ&printsec=frontcover&img=1&zoom=1&source=gbs_api
4) 1984 - ['George Orwell'] (2017) - http://books.google.com/books/content?id=hoWqAQAACAAJ&printsec=frontcover&img=1&zoom=1&source=gbs_api
5) 1984 : George Orwell - ['George GEORGE ORWELL'] (2021-10-06) - None
Which book did you think about? (Ctrl + Click to view images, c to cancel)
```

The listed elements now are the search results, with the title, author, publish date, and image. To open an image, use Ctrl + Click on the link. If you found which you want, simply type its number and hit Enter.

Shelves are self-created. At this point, you have no shelves ready, so just write the name of the shelf you want to create (or place the book, if the shelf already exists. Be careful, it is case-sensitive!). I'll put it on "Reading".

If you have already read the book, or started, you may now enter the dates you started and you ended it. You can skip this step with typing "n".

```
Which book did you think about? (Ctrl + Click to view images, c to cancel) 1
Which shelf? Reading
Do you want to set starting and ending dates? (y/n) y
Enter starting date ('---' to leave empty) 2026-06-25
Enter ending date ('---' to leave empty) ---
Book was placed on shelf Reading.
```

Now you have your library, with a book in it! Continue exploring the program as you wish!