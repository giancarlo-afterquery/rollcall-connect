# Roll Call: Connect your calendar

One static page. A person clicks Connect, approves a Google pop-up, and the page adds the Roll Call readers
(Rudra and Jordan) as readers on that person's primary Google Calendar. The pass from Google is used for
those calls only and then revoked. Nothing is stored.

- Google Cloud project: `aq-roll-call` (owners: Giancarlo, Rudra). Calendar API is on.
- To finish: create a "Web application" sign-in client in that project (consent screen: Internal), add the
  hosted address as an authorized JavaScript origin, and paste its client id into `CLIENT_ID` in `public/index.html`.
- Host: `npx firebase-tools deploy --only hosting` from this folder (after `npx firebase-tools login`).
- Readers are the `READERS` list in the page.
