# Installation

First and foremost, clone this repository to your computer:

```
git clone https://github.com/LeventeOrha/Alexandria.git
```

Then enter it,

```
cd Alexandria
```

At last, install it as a package (might require Admin priviliges):

```
pip install .
```

This command will install the whole repository, and all other, necessary packages. 

At first use, you need to include two API keys:
* Google Books API key
* Gemini API key

(both are free to use and create)

# Aquiring your API keys

## Google Books

1. Visit the following webpage: [Google Books](https://console.cloud.google.com/apis/credentials)
2. Accept the Terms of Service
3. Click on "Create a new project", and then name it however you want (suggesting "Alexandria" or "MyLibrary")
4. You do not need to add an Organization.
5. Click on "Create project", and wait until everything loads.
6. Switch to the "Enabled APIs & services" tab
7. Click on "Enable APIs and services"
8. Search for "Books API"
9. Pick "Books API" and click enable
10. Go back to the "Credentials" tab, and "Create credentials", then "API key"
11. Name the key (suggesting "GoogleBooks"), and at "Select API restrictions", pick "Books API"
12. You do not need to change anything else, click "Create"
13. Copy your API key, and paste it somewhere you can easily access it (e.g. Notebook app)

## Gemini

1. Visit the following webpage: [Gemini](https://aistudio.google.com/api-keys)
2. Accept the Terms of Service
3. Click on "Create API key" (top right corner)
4. Name it, if you want (not needed), and your project from the previous step should already be imported here, then "Create key".
5. Click "Copy key", and paste it next to your Google Books key (you'll need both later).
6. Now you can close both tabs, and go back to your terminal!

(Note: Gemini has a daily limit on chats with the free package, and it will reject new messages if you reach the limit. No billing will happen.)

# Start of use

Inside the folder `Alexandria`, run:

```
python master.py
```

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