# Roles

There are **five** user roles with distinct privileges in ATW.

## 1. User

Anybody can sign up as a regular user, which allows them to create their own unique list of books that can be shared.

<img width="435" height="377" alt="image" src="https://github.com/user-attachments/assets/6b6b0653-72a7-4ef9-9018-60c722f6df65" />

## 2. Creator

An author or illustrator who has a work that has been accepted into the directory. 

They can modify their public profile that is linked from books.

<img width="345" height="217" alt="image" src="https://github.com/user-attachments/assets/4d7998e4-ef36-4cfa-a5b0-c41e7d50f491" />

### How creators are linked to user accounts

Creators are stored in `/people` and are linked to user accounts via `/USER_ID/profile/personId`. Creators can be invited by email using the invitation form on the dashboard. When they sign up using the invite link, their user account is automatically given the creator role, **but is not linked to `/people`.**

When a new person submitted with the People Submission Form is approved, [updateSubmission](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/3f155b6196b25ccf388abd39d6dcbbb4a7a45533/src/store/submissions/people.js#L131-L142) will update `/USER_ID/profile/personId` to the matching `/people` id (although it currently sets it to `sub.createdBy` which seems like a bug).

- How can creators see their own books?
  - Books show up on the person detail page but not the dashboard or profile.

### How creators are linked to books

`/books/BOOK_ID/creators/PERSON_ID/author`
`/books/BOOK_ID/creators/PERSON_ID/illustrator`
`/books/BOOK_ID/creators/PERSON_ID/author-illustrator`

When a book submission is approved, any new creators will be added to the People directory.

Existing creators can be [added](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/3f155b6196b25ccf388abd39d6dcbbb4a7a45533/src/pages/BookEdit.vue#L94-L99) to or [removed](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/3f155b6196b25ccf388abd39d6dcbbb4a7a45533/src/pages/BookEdit.vue#L121-L125) from a book on the BookEdit page.

TODO:
- Why can't I remove a creator from a book on the BookEdit page?

## 3. Contributor  

An editor, publisher, or other industry professional who contributes books to the directory. They are the only user type besides advisors and owners who can submit books or bundles.

<img width="286" height="238" alt="image" src="https://github.com/user-attachments/assets/7d6680b5-a1bb-4ce6-adfd-2e38a6d58b2b" />


## 4. Advisor  

An elevated role that can submit and review book submissions, and manage invites of all user types.

<img width="525" height="514" alt="image" src="https://github.com/user-attachments/assets/b5879d42-2ea8-497e-8379-bb0ea89a81b7" />


## 5. Owner  

The founder and the webmaster have full access. They can "impersonate" any other role in order to view the site through their eyes. This is especially helpful for seeing what the dashboard looks like to a different role.

<img width="464" height="133" alt="Brave Browser 2025-11-11 11 03 56" src="https://github.com/user-attachments/assets/00d95ca9-b95b-40c6-9652-018f6634de12" />

# Implementation

## Authentication

Authentication is performed through Firebase using the email/password method. 

Users are stored with UID, email address, and encrypted password in the Authentication section of the Firebase console.

## Database

When a user is authenticated, a corresponding entry is created in the `users` collection in Firebase Realtime Database:

```json
  "users": {
    "WNnarvQO9kRvudXqKxeXQeFz3Ks2": {
      "profile": {
        "affiliations": {},
        "code": "tumbly-darling-red-panda",
        "email": "test@athousandworlds.org",
        "identities": {
          "033bd48e-b812-4784-a9c5-d6a0815cb7c6": true,
          "f7089d54-3377-4310-90c9-214a05af2d28": true
        },
        "submissions": {}
      },
      "roles": {
        "contributor": true
      }
    },
  },
```

## Rights

Access rights are granted to user roles based on a static [rights.js](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/src/rights.js) file. This **must** be manually reproduced in the Firebase authentication rules file [firebase.rules.json](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/firebase.rules.json).

> **Please check the actual [rights.js](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/src/rights.js) and [firebase.rules.json](https://github.com/a-thousand-worlds/a-thousand-worlds/blob/main/firebase.rules.json) files to make sure the below is accurate!!!**

### `rights.js`

```ts
/** Declarative granular rights for different roles.
 *
 * - Multiple roles are OR'd together
 * - Must be compatible with firebase.rules.json
 * - owner has all rights.
 */

export const rights = {
  invite: ['advisor', 'contributor', 'creator', 'user'],
  manageCollections: [],
  manageInvites: ['advisor'],
  editContent: [],
  editEmailTemplates: [],
  review: ['advisor'],
  submitBookOrBundle: ['advisor', 'contributor'],
  submitPerson: ['creator'],
  viewDashboard: ['advisor', 'contributor', 'creator'],
}

export const allowedInvitees = {
  user: ['contributor', 'creator', 'advisor', 'user'],
  contributor: ['advisor'],
  creator: ['advisor'],
  advisor: ['advisor'],
  owner: [],
}
```

### `firebase.rules.json`

```json
/* firebase realtime database access rules */
{
  "rules": {
    "cache": {
      ".read": true,
      ".write": "auth != null"
    },
    "books": {
      ".read": true,
      ".write": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true )"
    },
    "content": {
      ".read": true,
      ".write": "auth != null && root.child('users/'+auth.uid+'/roles/owner').val() === true"
    },
    "invites": {
      ".read": true,
      ".write": "auth != null && (auth.$uid === auth.uid || root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true || root.child('users/'+auth.uid+'/roles/creator').val() === true)",
      "$code": {
        "used": {
          ".read": true,
          ".write": "auth != null && root.child('users/'+auth.uid+'/profile/email').val() === root.child('invites/'+$code+'/email').val()"
        }
      }
    },
    "links": {
      ".read": true,
      ".write": "auth != null"
    },
    "logs": {
      ".read": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true )",
      ".write": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true )"
    },
    "people": {
      ".read": true,
      ".write": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true )"
    },
    "tags": {
      ".read": true,
      ".write": "auth != null && root.child('users/'+auth.uid+'/roles/owner').val() === true"
    },
    "submits": {
      ".read": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true )",
      ".write": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true || root.child('users/'+auth.uid+'/roles/creator').val() === true || root.child('users/'+auth.uid+'/roles/contributor').val() === true )",
      "$category": {
        "$sub": {
          ".read": "auth != null && root.child('users/'+auth.uid+'/profile/submissions/'+$sub).val() != null"
        }
      }
    },
    "users": {
      ".read": "auth != null && (root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true )",
      ".write": "root.child('users/'+auth.uid+'/roles/owner').val() === true",
      "$uid": {
        // contributors and owners can be loaded individually (e.g. in the RecommendedBy component)
        ".read": "root.child('users/'+$uid+'/roles/owner').val() === true || root.child('users/'+$uid+'/roles/contributor').val() === true || (auth != null && ($uid === auth.uid || root.child('users/'+auth.uid+'/roles/owner').val() === true || root.child('users/'+auth.uid+'/roles/advisor').val() === true) )",
        ".write": "auth != null && $uid === auth.uid",
        "roles": {
          ".read": "auth != null && $uid === auth.uid",
          ".write": "auth != null && root.child('users/'+auth.uid+'/roles/owner').val() === true"
        }
      }
    }
  }
}
```