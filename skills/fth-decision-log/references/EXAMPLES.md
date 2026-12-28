# Decision Log — Examples

## 1. A feature from a loose brief

**Prompt:** "Add a favorites feature to the recipe app."

Running log during the work:

```
- [impact: high]   Decision: favorites stored per account on the server | Options: localStorage only; both with sync | Why: users already sign in and switch between phone and laptop
- [impact: medium] Decision: heart icon on the recipe card, top right | Options: bookmark icon; "Save" text button | Why: the app already uses a heart for likes in comments
```

The second entry exposed a conflict: the heart already means "like". It was changed to a bookmark icon and the log updated, since the final choice is what gets reported.

Final report:

| Decision | Other options considered | Why |
|---|---|---|
| Favorites are stored per account on the server | Browser storage only; browser storage synced on sign-in | Users sign in and switch devices; favorites must follow them |
| Removing a favorite is instant, with a 5-second "Undo" toast | Confirmation dialog; no undo | Removal is easy to do by accident and cheap to reverse |
| Bookmark icon on the card, top right | Heart icon; "Save" text button | The heart already means "like" in comments |
| Favorites page sorted by date added, newest first | Alphabetical; by cooking time | Users usually look for what they saved recently |
| Empty favorites page shows three popular recipes | Plain "No favorites yet" text | Gives a first action instead of a dead end |

## 2. A small task

**Prompt:** "Rename the `getUsr` helper to something clearer."

Final report:

- Named it `getCurrentUser` (considered `fetchUser`; `loadUser`) because it reads the signed-in user from the session and never takes an id.

## 3. Nothing to report

**Prompt:** "Change the button color to #0F766E as in DESIGN.md."

Final report: "No decisions beyond the prompt."
