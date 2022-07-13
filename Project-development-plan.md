**Stage 1 (MVP)**
- [x]. Project setup
- [x]. Basic page structure create
- [x]. Quotes storage system (JSON-file)
- [x]. Random quote display
- [x]. Display quote, author, source and tags
1. Button to display the next quote
<br>

**Stage 2**
1. List of authors (filter links)
1. Tag list (filter links)
1. Breadcrumb display — display applied filters?
1. Filtering - when clicking on an author's or tag's link (in the list or next to a quote), display only quotes from this author/section. At the same time, refresh the breadcrumbs.
<br>

**Stage 3**
- [x]. Transferring a storage system to a database ([Airtable](https://airtable.com/) now)
1. Creation and configuration of a special backend server. Presumably it will be [Node.js](https://nodejs.org/en/) and [Express](https://expressjs.com/)
1. Ability to add your own quotes - personal account
   1. registration - email
   1. generating and sending a password to the mail + the ability to change + the ability to set a login (in addition to the email address)
   1. authorization - email/login + password
   1. the ability to adjust the password and mail
   1. add quote form (fields: quote, author, source, tag)
   1. user data: name, place, year of birth, about yourself, photo, contact links. Ability to make each field public/hidden.
<br>

**Stage 4**
1. Filter by quote source:
   1. quotes added by the creator of the site,
   1. quotes added by users,
   1. quotes added by a specific user (user page),
   1. all quotes
<br>

**Stage 5**
1. Quote moderation system
<br>

**Next**
1. Search system (by qoutes text, by users, by authors, by tags, by sources)
1. Select few categories to display (filter)
1. Remember the filter for the user - only filtered ones will be shown
1. Quote counter for each category (tag, author...)
1. «Copy to clipboard» button
1. Share functionality (nice presentation of the quote, including for embedding in social networks)
1. Admin panel
   1. editing quotes (text, author, source, categories)
   1. private/public flag
   1. «Show in "Quotes of the day"» flag
   1. browser/phone integration - show a random quote once a day (quotes of the day)
1. User page
   1. display user quotes that are hidden for other users
   1. subscription to other people's pages + update notifications
   1. a set of quotes visible only for me
   1. share your page with quotes, or keep it for yourself
1. Mobile version of application (prototype -> design -> frontend)
1. Multilingual support
1. Create personal collections of quotes
1. Favorites functionality 
