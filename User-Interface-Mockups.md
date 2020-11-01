![User Interface Mockups](https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_whole.jpeg)
Link to original document: https://lucid.app/documents/view/65ea6b1d-ebdf-47a5-b4ab-663297c26407

## Login/Signup and Home
<img src="https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_login:signup:home.jpeg" width=500>

*Related User Stories: US 02.01.01*
<br/> <br/>
When the app is first opened the user will be presented with a login screen whereupon they can login with existing credentials or sign-up with new ones. If a user is signing up, their username is checked against the database to ensure it is unique, and after successfully signing up they are automatically logged in. Upon logging in, a user is sent to the home page of the app where they can navigate to their [book shelves](#book-shelves), the [search bar](search), or their [account](#my-account). 

## Search
<img src="https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_search.jpeg" width=700>

*Related User Stories: US 02.03.01, US 03.01.01, US 03.02.01, US 04.01.01, US 08.03.01*
<br/> <br/>
To search the app's database for books or other users, the current user must enter a keyword(s) and click the search button (or return button on the keyboard). If there are results found, they are displayed in a list and the user can select one to show more details. If they select a book, they will presented with all its public details. Here they can select the book's picture to view it in more detail, select listed owner of the book to view the user's profile or they may also make a request for the book if it is currently available. If the current user selects a profile from the search results, they will be presented with that user's public profile page. 

## My Account
<img src="https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_myAccount.jpeg" width=1100>

*Related User Stories: US 02.01.01, US 04.03.01, US 04.04.01, US 05.01.01, US 05.02.01, US 05.03.01, US 09.01.01*
<br/> <br/>
On the "My Account" page, the current user can see their publicly available contact information as well as their notifications and books with requests on them. Under the "Notifications" tab on their account page, the current user can select a specific notification to read it's details. Under the "Books with Requests" tab, the user can see a list of books they own that have pending requests on them. Selecting one of these books takes them to another page where they can select the book to view it's details or select any of the pending requests to accept them, deny them, or [view the profile](#search) of the user making the request. If the current user accepts a request, they must set the geo-location where the book is to be exchanged; once a request is accepted all others are denied automatically. If, after denying a request, there are no longer any more requests on the book it is removed from the "Books with Requests" tab. 

To make changes to their account the user can select the settings button in the top-right corner. 

### My Account Settings
<img src="https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_myAccountSettings.jpeg" width=800>

*Related User Stories: US 02.02.01, US 04.03.01*
<br/> <br/>
Under their account settings, the current user can change any of their contact information, the biography displayed on their account, their password, or their notification settings. The notification settings dictate what kinds of notifications they user will receive alerts for (ie. a banner pop-up and a badge on the "My Account button in the bottom navigation bar), although all notifications will appear on their [account page](#my-account) regardless. The current user can choose to delete their account and upon confirmation all their associated data is deleted from the database and they are returned to the [login page](#login/signup-and-home). When the user selects "logout", they are logged out of the app and returned to the initial [login page](#login/signup-and-home). 

## Book Shelves
<img src="https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_shelves.jpeg" width=1300>

*Related User Stories: US 01.01.01, US 01.02.01, US 01.03.01, US 01.04.01, US 01.05.01, US 01.06.01, US 01.07.01, US 04.02.01, US 05.04.01,  US 06.03.01, US 08.01.01, US 08.02.01, US 08.03.01, US 09.02.01*
<br/> <br/>
The current user has three bookshelves: "My Books", "Borrowed", and "Requested". 

The "My Books" shelf lists the books that the current user owns, each book in the list displayed with its photo, title, author, and status. The displayed list of books can be filtered by status by selecting the options button in the top-right corner. Selecting a book will bring up a page displaying all the books information: photo, title, author, status, borrower (if applicable), ISBN, description, and any pending requests (if applicable). When viewing a book, the user can edit the book's details if the book is not currently borrowed (ie. available and in their possession). The user may also add a new book to this shelf by selected the add button in the top-right of the interface whereupon they must enter all the necessary information. 

The "Borrowed" shelf lists all the books in their possession that they are borrowing from another user. Selecting a book will bring up a page displaying its information, as well as the option to scan the ISBN to denote it as available to return it.

The "Requested" shelf lists all the books that the current user has a pending or accepted request on. Selecting a book with a pending request will bring up a page displaying its information. Selecting a book with an accepted request brings up a page that not only displays the book's information, but also allows the user to view the geo-location where they are to acquire the book and to confirm their borrowing of the book by scanning it's ISBN. Once a book is confirmed is borrowed, it's status is changed and it is moved from this shelf to the "Borrowed" shelf. 

## ISBN Scanner 
<img src="https://github.com/CMPUT301F20T25/Alexandria/blob/main/doc/.github/images/mockups_HomeISBNScanner.jpeg" width=800>

*Related User Stories: US 06.01.01, US 06.02.01, US 07.01.01, US 07.02.01*
<br/> <br/>
This ISBN scanner is accessed from the [home page](#login/signup-and-home) by selecting the button in the top-right of the interface. When an valid ISBN is scanned, if the book is found in one of the current user's [shelves](#book-shelves) one of the following will occur depending on the book's status. If they are the owner of the book they can change the status to "borrowed" of book they are lending, or confirming the return of one of their books from a another user. If they are not the owner of the book, they can confirm the status of "borrowed" of a book they are receiving from another user, or change the status of a book to "available" when returning it to the owner. 

If the book is completely unknown, in that there is no found association to the current user, then they are given the option to add it as a new book to their "My Books" shelf. If they choose to do so, the book's information (title, author, ISBN, and description) will be automatically filled it, though they will be able to edit it if they choose. 
