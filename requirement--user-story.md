https://docs.google.com/document/d/10FY6OpKpqCaPAFm6kMQY141vZrEC1WgQd_3yXfQzpWI/edit?usp=sharing

The pdf file is also updated in GitHub.

**Books**

`US 01.01.01`
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).

| Title | Information |
| --- | --- |
| Use Case Name | US 01.01.01 |
| Participating Acto | Book owner |
|Goal|add a book , each denoted with a clear,suitable description|
|Trigger|The owner clicks the “add” button in “own” interface|
|Precondition|The book owner is qualified to add a book(there may be some restrictions later, like credit)|
|Postcondition|On success, a book is added and it has a clear, suitable description|
|Basic Flow|1.The book owner click the “add” button in own interface|
| |2. System turns to a new interface to edit the book|
| |3. The book owner fills basic information about the book, name, author, ISBN.|
| |4. The book owner clicks the “save” button to save or “cancel” to leave the edit page.|
|Exception|4. The book owner doesn’t fill all the required information about the book, but he clicks the “save” button.|
| |   4.1 Display an error message |
| |   4.2 The information will not be saved, user stay in the this interface.|

`US 01.02.01`As an owner, I want the book description by scanning it off the book (at least the ISBN).

| Title | Information |
| --- | --- |
|Use Case Name |  US 01.02.01|
| Participating Actor | Book owners |
| Goal| Get the description after scanning the book’s ISBN|
| Trigger|The owner scan the book or enter the ISBN |
| Precondition| The user has a camera or a picture of the book, or knows the ISBN of it|
| Postcondition| On success, the book owner gets the description of the book|
|Basic Flow|1. The book owner scan the book or enter the ISBN |
| | 2. The system records the ISBN and add it to description automatically. |
|  |  3. The user clicks “finish” button, and see ISBN occur on the description.|
|Exception |1. The ISBN is wrong (doesn’t match the name of the book)|
| |   1.1 show error message |
| |    1.2 prompt the user to enter ISBN or scan it again|

`US 01.03.01`As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.

| Title | Information |
| --- | --- |
| Use Case Name| US 01.03.01 |
| Participating Actor | Book owner or borrower |
|Goal | A book has a status of one of: available, requested, accepted or borrowed.|
| Trigger|The user clicks the book to see the status. |
| Precondition| The owner updates the status.|
| Postcondition|On success, the status of the book is shown. |
|Basic Flow | 1.The owner or borrower click the book to view the status|
| |2. The system shows the status of a book|
|Exception |No, this is a “click and then show information” case.|

`US 01.04.01`As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.

| Title | Information |
| --- | --- |
| Use Case Name| US 01.04.01 |
| Participating Actor |Owner of books|
|Goal |view a list of all the books and their description, status, and current borrowers |
| Trigger|The owner click the button “My Books”|
| Precondition|The owner owns at least one book, or the list is empty |
| Postcondition|On success, a list of all the books he owns is shown with status|
|Basic Flow | 1. The owner click the button “My Books”|
| |2. The system turns to another interface and list all the books the user owns and their status.|
|  | 3. The book owner clicks one of his books. |
| |4. The system turns to another interface, show the detailed information of the book he chose like descriptions and current borrower. |
|Exception |No, this is a “click and then show information” case. |

`US 01.05.01`As an owner, I want to view a list of all my books, filtered by status.

| Title | Information |
| --- | --- |
| Use Case Name|US 01.05.01  |
| Participating Actor |Owner of books|
|Goal |view a list of all the books I own which are filtered by status |
| Trigger| The owner click the button “My Books”,and then clicks the button “filtered by status”|
| Precondition| The owner owns at least one book, if not the list is empty.|
| | The owner is in the “My Book” interface.|
| Postcondition|On success, the list of all the books I own is shown and filtered by status |
|Basic Flow |1.The owner clicks the button “filtered by status”. |
| |  2.The system sort the books in the order: available, requested, accepted,  borrowed. and shows it to the owner.|
|Exception | No, this is a “click and then show information” case.|

`US 01.06.01`As an owner, I want to view and edit a book description in my books.

| Title | Information |
| --- | --- |
| Use Case Name|US 01.06.01  |
| Participating Actor | Owner of books. |
|Goal | View and edit a book description.|
| Trigger| The owner clicks the “edit” button in each book’s information interface|
| Precondition| 1.The owner has chosen a book in “My Books” interface.|
| | 2. The system has turned to a single book information interface|
| Postcondition|On success, the owner views and edits a book description and saves data. |
|Basic Flow | 1.The owner chooses a single book from the book list in “own” interface.|
| | 2. The system turns to the single book information interface. |
|  | 3. The owner click the “edit” button. |
| | 4. The information of the book can be edit, like status( choose from the 4 status) description, book name, author.|
| |5. The owner clicks the “save” button, the system saved those changes. or the owner click “cancel”, then go back to step 2|
|Exception |5. The owner tries to edit the description, but left it empty.|
| | 5.1 The system shows the error message: “The description cannot be empty”|
| |5.2 The system stay in the edit interface to continue edit|

`US 01.07.01`As an owner, I want to delete a book in my books.

| Title | Information |
| --- | --- |
| Use Case Name| US 01.07.01 |
| Participating Actor |Owner of books|
|Goal |Delete a book in my books. |
| Trigger| The user clicks the delete button in the edit interface.|
| Precondition|The status of the chosen book is available (Deleting this book will not affect the owner’s borrowers. |
| Postcondition| On success, 1.the book is deleted from the owner’s book list.|
| |2. The book is deleted from the borrower’s list.|
|Basic Flow |1.The user chooses one book in “own” interface|
| |2. The system turns to single book information interface|
|  |3. The owner click the delete button.  |
| |4. The book is delete from the owner’s book list.|
|Exception | 1.The user clicks the delete button for books with their status not available.|
| |  1.1 The system shows error message: “Deleting is not permit until it’s statu is available”|
| |   1.2 System stay in the edit interface.|