# Google Books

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

# Gemini

1. Visit the following webpage: [Gemini](https://aistudio.google.com/api-keys)
2. Accept the Terms of Service
3. Click on "Create API key" (top right corner)
4. Name it, if you want (not needed), and your project from the previous step should already be imported here, then "Create key".
5. Click "Copy key", and paste it next to your Google Books key (you'll need both later).
6. Now you can close both tabs, and go back to your terminal!

(Note: Gemini has a daily limit (20 messages) on chats with the free package, and it will reject new messages if you reach the limit. No billing will happen.)