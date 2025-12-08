Books can be submitted to the directory by [Contributors](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#3-contributor), [Advisors](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#4-advisor), and [Owners](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#5-owner) via the [Book Submission Form](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/src/pages/BookSubmissionForm.vue).

<img width="400" alt="image" src="https://github.com/user-attachments/assets/97dd7b80-960e-44e7-af2c-2f62e5798b5f" />

# Steps

1. Authorized users fill out the book submission form with one or more books.
   - Books in progress are stored in the Vue template under `this.submissions`.
   - Books in progress are autosaved to the user's profile under `profile.draftBooks` via [saveBookSubmissionsDraft](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/src/store/user.js#L197).
2. As soon as title, author, and illustrator are filled out, [findBookByKeyword](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/src/util/findBookByKeyword.js#L3) is called to search Amazon for the top match.
   - The [amazonSearchBook](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/functions/amazonSearchBook.js) endpoint must be configured with `VUE_APP_AMAZON_SEARCH_BOOK_URL` and deployed to Firebase functions.
   - Returns `isbn` and `thumbnail`
   - Can be hosted with the Firebase emulator locally by running `npm run emulate` (which runs `firebase emulators:start --only functions`)
   - e.g. http://127.0.0.1:5001/a-thousand-worlds/us-central1/amazonSearchBook?keyword=catia%20chien%20fireworks
3. If a match is not found, the user is prompted to enter the ISBN.
4. When the user clicks "Submit for Review" (or for owners: "Add to Directory"), `submitForReview` is called and the submissions are dispatched to [store/submissions/books/submit](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/src/store/submissions/books.js#L24).
   - Book submissions are stored in Firebase in `/submits/books`.
   - The submissions are added to the user's profile under `submissions` with `pending: true`.
   - The user profile's `draftBooks` are cleared.
   - Owner submissions are autoapproved.
   - The admin is notified via email that a book was submitted using the `email/submissions/pending/book` content template.
5. Owner or advisor logs in and sees the new submission on their dashboard under "Review Submissions".