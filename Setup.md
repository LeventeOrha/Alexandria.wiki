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

See the rest in one of these
- [Start with CMD version](https://github.com/LeventeOrha/Alexandria/wiki/Start-with-the-CMD-version)
- [Start with GUI version]()