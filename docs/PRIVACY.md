# jab privacy policy

Last updated: October 22, 2026

jab is a smart Tab key: a browser extension that highlights the control you most likely want next when you press Ctrl+., and uses it when you press Enter.

## What jab reads

When you press Ctrl+., jab reads the page you are on, in your browser:

- the focusable controls (links, buttons, fields): their kind, label, link address, position, size, look, and the text around them;
- whether a field is filled in (not what is typed in it);
- the page's address, title, description and main heading.

## What jab does with it

It ranks the controls on your own device, with a model that ships inside the extension, and highlights the best ones.

- Nothing is sent anywhere. jab makes no network requests and loads no files: its model is part of its own script.
- Nothing is stored. What jab reads is discarded as soon as the ranking is done; it keeps no history, no logs and no settings (your
  browser keeps jab's shortcut).
- Nothing is shared or sold, and jab has no analytics, ads or third-party code.

## Permissions

jab can read a page only after you press its shortcut there. Chrome then gives it access to that tab until the page closes (`activeTab`),
and jab adds its script to the page (`scripting`). It asks for no other permissions and reads no other page or tab.

## Contact

Questions: open an issue at <https://github.com/netanel-haber/jab/issues>.
