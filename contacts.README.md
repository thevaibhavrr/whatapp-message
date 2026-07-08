contacts.json — quick instructions

- Open `contacts.json` in VS Code.
- Add or edit entries as an array of objects with `name` and `phone` (10 digits).

Example entry:

```
{
  "name": "Rajesh",
  "phone": "9876512345"
}
```

- Save the file. If you use `contacts.html` in the same folder, you can copy/paste these entries into the UI or implement a loader to read this JSON (browser pages can't read local files without user action).
- Keep the file valid JSON (no trailing commas).
