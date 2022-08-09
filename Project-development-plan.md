**Stage 1 (MVP)**
- [x] Project setup
- [x] Basic page structure create
- [x] Quotes storage system (JSON-file)
- [x] Random quote display
- [x] Display quote, author, source and tags
- [x] Button to display the next quote
<br>

**Stage 2**
- [x] List of authors (filter links)
- [x] Tag list (filter links)
- [ ] Breadcrumb display — display applied filters?
- [ ] Filtering - when clicking on an author's or tag's link (in the list or next to a quote), display only quotes from this author/section. At the same time, refresh the breadcrumbs.
<br>

**Stage 3**
- [x] Transferring a storage system to a database ([Airtable](https://airtable.com/) now)
- [ ] Creation and configuration of a special backend server. Presumably it will be [Node.js](https://nodejs.org/en/) and [Express](https://expressjs.com/)
- [ ] Ability to add your own quotes - personal account
   - [ ] registration - email
   - [ ] generating and sending a password to the mail + the ability to change + the ability to set a login (in addition to the email address)
   - [ ] authorization - email/login + password
   - [ ] the ability to adjust the password and mail
   - [ ] add quote form (fields: quote, author, source, tag)
   - [ ] user data: name, place, year of birth, about yourself, photo, contact links. Ability to make each field public/hidden.
<br>

**Stage 4**
- [ ] Filter by quote source:
   - [ ] quotes added by the creator of the site,
   - [ ] quotes added by users,
   - [ ] quotes added by a specific user (user page),
   - [ ] all quotes
<br>

**Stage 5**
- [ ] Quote moderation system
<br>

**Next**
- [ ] Search system (by qoutes text, by users, by authors, by tags, by sources)
- [ ] Select few categories to display (filter)
- [ ] Remember the filter for the user - only filtered ones will be shown
- [ ] Quote counter for each category (tag, author...)
- [ ] «Copy to clipboard» button
- [ ] Share functionality (nice presentation of the quote, including for embedding in social networks)
- [ ] Admin panel
   - [ ] editing quotes (text, author, source, categories)
   - [ ] private/public flag
   - [ ] «Show in "Quotes of the day"» flag
   - [ ] browser/phone integration - show a random quote once a day (quotes of the day)
- [ ] User page
   - [ ] display user quotes that are hidden for other users
   - [ ] subscription to other people's pages + update notifications
   - [ ] a set of quotes visible only for me
   - [ ] share your page with quotes, or keep it for yourself
- [ ] Mobile version of application (prototype -> design -> frontend)
- [ ] Multilingual support
- [ ] Create personal collections of quotes
- [ ] Favorites functionality 
