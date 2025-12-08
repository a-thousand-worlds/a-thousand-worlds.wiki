Books can be submitted to the directory by [Contributors](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#3-contributor), [Advisors](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#4-advisor), and [Owners](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#5-owner) via the [Book Submission Form](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/src/pages/BookSubmissionForm.vue).

People can be submitted to the directory by other [Creators](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#2-creator) and [Owners](https://github.com/a-thousand-worlds/a-thousand-worlds/wiki#5-owner) via the [People Submission Form](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/src/pages/PeopleSubmissionForm.vue).

<img width="400" alt="image" src="https://github.com/user-attachments/assets/97dd7b80-960e-44e7-af2c-2f62e5798b5f" />

# Books 

## Submission Form

1. Authorized users fill out the book submission form with one or more books.
   - Books in progress are stored in the Vue template under `this.submissions`.
   - Books in progress are autosaved to the user's profile under `profile.draftBooks` via [saveBookSubmissionsDraft](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/src/store/user.js#L197).
2. As soon as title, author, and illustrator are filled out, [findBookByKeyword](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/src/util/findBookByKeyword.js#L3) is called to search Amazon for the top match.
   - The [amazonSearchBook](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/functions/amazonSearchBook.js) endpoint must be configured with `VUE_APP_AMAZON_SEARCH_BOOK_URL` and deployed to Firebase functions.
   - Returns `isbn` and `thumbnail`
   - Can be hosted with the Firebase emulator locally by running `npm run emulate` (which runs `firebase emulators:start --only functions`)
   - e.g. http://127.0.0.1:5001/a-thousand-worlds/us-central1/amazonSearchBook?keyword=catia%20chien%20fireworks
3. If a match is not found, the user is prompted to enter the ISBN.
4. When the user clicks "Submit for Review" (or for owners: "Add to Directory"), `submitForReview` is called and the submissions are dispatched to [/store/submissions/books/submit](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/73c0a76bf51243cfe1971433135dd1f13270a257/src/store/submissions/books.js#L24).
   - Book submissions are stored in Firebase in `/submits/books`.
   - The submissions are added to the user's profile under `submissions` with `pending: true`.
   - The user profile's `draftBooks` are cleared.
   - Owner submissions are automatically approved.
   - The admin is notified via email that a book was submitted using the `email/submissions/pending/book` content template.

## Approval

1. Owner or advisor logs in and sees the new submission on their dashboard under "Review Submissions".
2. If a submission is [rejected](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/c146dd5c029c8daf06d0a4b49ef6dc605e5ebb9a/src/store/submissions/books.js#L148):
   - Update user profile submission status in Firebase `/USER_ID/profile/submissions` to rejected.
   - Update book submission status in Firebase `/books` to rejected.
3. If a submission is [approved](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/c146dd5c029c8daf06d0a4b49ef6dc605e5ebb9a/src/store/submissions/books.js#L181):
   - Search Firebase `/people` by name (excluding diacritics and white-space) to find a matching creator.
   - If there's no match, add a new author, illustrator, or author-illustrator.
   - Add the book to Firebase `/books`, including `cover.downloadUrl` and/or `cover.base64`.
   - Update user profile submission status in Firebase `/USER_ID/profile/submissions`.
   - Update book submission status in Firebase `/books`.
4. [Send an email to the submitter](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/c146dd5c029c8daf06d0a4b49ef6dc605e5ebb9a/src/store/submissions/books.js#L308) when all books in their submission group have been approved or rejected using the `email/submissions/approved` or `email/submissions/approved` template.

# People

## Submission Form

1. A creator or owner [submits](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/c146dd5c029c8daf06d0a4b49ef6dc605e5ebb9a/src/store/submissions/people.js#L15) a person using the PeopleSubmissionForm.
2. Submission is saved to Firebase `/USER_ID/profile/submissions`.
3. If submitted by the owner, it is automatically approved.
4. Otherwise, the admin is notified with the `/email/submissions/pending/people` template.

## Approval

1. Owner or advisor logs in and sees the new submission on their dashboard under "Review Submissions".
2. If a submission is [rejected](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/c146dd5c029c8daf06d0a4b49ef6dc605e5ebb9a/src/store/submissions/people.js#L145):
   - Mark user profile submission as rejected.
   - Email submitter.
3. If a submission is [approved](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/c146dd5c029c8daf06d0a4b49ef6dc605e5ebb9a/src/store/submissions/people.js#L203):
   - Mark user profile submission as approved.
   - Find an existing creator from Firebase `/people` by id or name.
   - Save `photo.downloadUrl` so that backend function can save the photo.
   - Send email to submitter