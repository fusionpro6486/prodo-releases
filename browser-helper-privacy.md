# Prodo browser helper: privacy

The Prodo browser helper is a companion to the Prodo desktop app. It only
does something on a computer where Prodo is installed.

**What it reads.** The web address of the page each tab is opening, so it can
tell whether that site is one you listed as blocked or as a short visit in
Prodo.

**Where that goes.** Nowhere off your computer. The helper only talks to
Prodo's own page server on your computer (`127.0.80.1`). It asks which sites
are blocked right now and, when you open a short-visit site, tells Prodo to
start the visit, and to stop it when no tab shows that site any more. When a
site you allowed in Prodo is open, it tells Prodo that too, so videos inside it
can play. Nothing is sent to the developer or anyone else, and there
are no ads, analytics or trackers.

**What it stores.** Nothing permanent. The list of sites stays in Prodo on your
computer; the helper keeps it in memory and asks Prodo again every 30 seconds.
Until you close the browser, it also remembers which open tabs show one of your
short-visit sites, and a random number that tells Prodo your browsers apart.

**What it changes.** When a site is blocked, or a short visit is over, it
moves that tab to Prodo's page. It changes nothing else.

Questions: open an issue on this repository.
