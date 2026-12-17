# jointurntracker

Static hosting for the TurnTracker join domain (`jointurntracker.veryclever.org`),
used for Universal Links (see TurnTracker `docs/ARCHITECTURE.md` §6,
"Joining without the app").

Only two things live here:

- `.well-known/apple-app-site-association` — lets iOS open the TurnTracker app
  from a `https://jointurntracker.veryclever.org/j#...` link.
- `j/index.html` — for phones without the app: a script reads the link's URL
  fragment and redirects to the web companion served by the table's iPad on the
  local Wi-Fi.

No game data, addresses, or tokens ever reach this server: browsers do not send
the fragment, and this page just bounces the phone to the LAN. Kept tiny on
purpose — this repo is public, the app's source repo is not.
