# Changelog

*English · [Italiano](CHANGELOG.it.md)*

What changes for whoever uses the program, newest first. Every version is published as an
[installer package](../../releases) for Windows x64, in two setup languages.

---

## 1.52.0 — experience profile, multiple selection and app card

**New features**
- **Experience profile**: *File > Preferences > Profile* chooses the language and how DYNAMO is
  used — Administrator (all functions), Developer (extensions, containers and symbols) or Service
  management (status, start, stop and restart, logs and sessions). Features you do not need
  disappear from menus, the toolbar and windows. It is a convenience chosen by whoever uses the
  program, not a protection. The installer can preset the computer's profile, and each profile has a
  short description, under the choice in the installer and in Preferences.
- **Multiple selection in the extensions list**: select several rows (Ctrl or Shift) and run
  Install, Uninstall, Update now, Update in window and Upgrade data on all of them at once. A single
  confirmation lists the extensions, and those left out with the reason. Uninstalling several
  extensions always keeps their data (to delete data, uninstall one extension at a time) and leaves
  out any that installed, unselected extensions still need; dependents chosen together are
  uninstalled first.
- **App information**: new command in the extensions list (Advanced menu, right-click or
  double-click on the row) that opens a card with all the details of the extension — name,
  publisher, version, state, identifiers, synchronization and updates —; on an OnPrem server also
  the summary, description and addresses (website, help, license, privacy) declared by the app. For
  apps listed on AppSource it adds the logo, price, rating, categories, description and the
  publisher's links, with a button to open the app's page. When an update is available, the card has
  "Update now" and, when opened from the list, "Update in window" buttons: they start the same
  update as the list, with the same confirmation.
- **Online sandboxes: Match production env.**: for 72 hours the sandbox uses the database
  configuration of a production environment, then goes back to its own by itself. The environment
  restarts, and the tenant can ask for it at most three times a month: the details card shows how
  many requests are already used and the confirmation repeats it. Administrator profile only.
- **Links: copy, show and duplicate**: the right-click menu copies the address, shows it as a QR
  code to scan with your phone ("Show link") and duplicates a link (the new-link window opens with
  the same settings; nothing is created until you confirm). "Show link" is also available for
  targets, where it shows the address "Open Web client" would open, and the toolbar has the new
  **Link** button.
- **Extensions list: "Not installed" filter**: the state filters are now All · Installed · Not
  installed; the last one shows extensions that are published but not installed (for example,
  previous versions to remove).

**Improvements**
- **AppSource catalog**: the panel below the list is replaced by a full-height grid. Double-clicking
  an app (or "App information") opens the full card.
- **Schedule the update**: in the details card of an online environment, the "Change" button next to
  "Scheduled date" opens the same window; after you confirm, version and date refresh by themselves.
  Choosing today's date is no longer rejected as "in the past": the update starts in today's update
  window, or right away if "Start also outside the update window" is ticked.
- **Companies list**: "Open" opens the Web client on the chosen company without changing the default
  company already set (it sets it only if the target has none). New right-click item "Set as
  default". The "Copy ID" button is gone: copy the ID from the right-click menu with "Copy cell
  value".
- In the event logs the "Search" button is now called "Refresh".

**Fixes**
- In *Preferences* the list of sections scrolls, and the last one (Privacy) is no longer cut off.
- In *Add tab* the label you chose stays on the tab after the connection is set up, instead of
  reverting to the server or tenant name.

---

## 1.51.0 — Docker containers, per-tab settings and reorganized menus

**New features**
- **Business Central Docker containers**: you create them on this computer or on a host in the list
  and manage the instances they hold. They appear in their host's tab as `BC [container name]`, with
  the same operations as installed instances (extensions, sessions, configuration, license,
  symbols). From Development > Container you create, start, stop, restart and remove them; stopping
  or removing asks for confirmation, and removal also deletes the container's data. The functions
  are **off by default**: turn them on from *File > Preferences > Developer*. While they are off the
  program does not query Docker on the hosts, and the containers already in the list stay hidden.
- **Event log for servers and containers too**: it shows the Windows events of an on-premises
  instance or a container (the Application log and the Business Central Server Admin channel) with
  level, date and time, ID, source and message. It opens on the last seven days; the period is
  changed and re-read with "Search", and the list narrows by level, log and text. Nothing changes on
  online targets.
- **Tab settings**: the first entry of a tab's right-click menu and of the "Tab" menu. "Appearance"
  holds the label and color; "Browser" picks a browser and profile just for the links, Web client,
  Admin center and online sign-in of that tab ("Use global settings" is on by default). The choice
  stays on the computer and does not travel with the exported list.
- **Browser for links**: in *File > Preferences > Browser* you choose which of the installed browsers
  opens the Web client, the Admin center, links and online sign-in; for Chrome, Edge, Brave, Vivaldi,
  Chromium and Firefox you also choose the profile. By default the Windows default browser is
  followed.
- **Publish from a folder to online environments: only what is newer**: without ForceSync, the apps
  in the folder whose version is equal to or older than the installed one end at once as "Skipped",
  with the reason, without waiting for Business Central to answer. You can point at the folder
  holding all the environment's apps and update only the new ones; with ForceSync everything is sent.

**Improvements**
- **Open Web client** opens straight on the default company, with no window: the company is asked
  only the first time (or never, with a single company) and the one chosen becomes the default. In
  the company list a star marks the default and the new "Open" button (or a double click on the row)
  enters another company, making it the new default.
- A **double click on a target** opens the Web client instead of the information card, which stays
  in the menu and the right-click menu.
- **Menus organized by object**: "Tab" holds everything about the tab, "Target" (formerly
  "Environment") everything about the rows, and the preferences are in "File". The "Status" and
  "Tools" menus are gone, and a few entries were renamed: "Settings" is now "Preferences", "Local
  history" is now "Application log" and "Refresh list" is now "Refresh target list". All functions
  are still available.
- **Dependent apps when publishing**: when an app is not published, the ones that depend on it are
  attempted anyway (if the prerequisite is really missing, Business Central says so). In the publish
  window, with more than one app, the new "Skip apps that depend on one that was not published"
  checkbox brings the skip back. It applies to online and on-premises environments.
- When Docker is not accessible the container list says so; **Error and Warning** have distinct
  colors.

**Fixes**
- **Start, Stop and Restart no longer hang**: while the operation runs, the service state is checked
  every minute, and if it shows stopped (or still running, for a stop) on two checks in a row the
  operation is interrupted and the queue row ends with a message saying so.
- **Recreated or restored online environments**: under the same name, operations no longer fail with
  "The specified company id doesn't exist"; the company to use is checked at every start and fixed
  automatically.

**More care on production systems**
- The confirmations for creating, copying, restoring an online environment and changing its update
  window default to "No" and name the tenant by its identifier, not just the tab label.
  Confirmations about a container show its name; starting an instance in a stopped container warns
  that the container is started.
- "Retry" asks for confirmation again also for data upgrade, license import, AppSource installation
  and publications that remove previous versions.
- Uninstalling an on-premises extension says it applies to every tenant of the instance, and
  republishing the same version (ForceSync) stops, touching nothing, on an instance with more than
  one tenant.
- More executable file types in links (such as `.cpl` and `.msc`) ask for confirmation before
  opening.

---

## 1.50.0 — Notes tab, export by tab, and a local history with every step

**New features**
- **Notes tab**, next to Targets and Links: free notes on the tab, to add, edit, delete and reorder. A
  note can be marked **Important**: it shows in red and, when the tab has at least one, in a banner
  above the targets grid — two lines at most, with an ellipsis when it does not all fit; clicking the
  banner opens the Notes tab.
- **Export and import by tab**: the export window lets you choose which tabs go in the file — a single
  server or tenant to share with a colleague, or the whole list as a personal backup — and whether to
  include the **links** (on by default) and the **notes** (off by default, since a note may hold
  personal or confidential information). A tab's right-click menu has a new "Export tab…" shortcut.
  Importing adds to an existing tab only the links and notes it is missing. Favourites and hidden rows
  no longer travel in the file.
- **Local history with every step**: an operation is no longer reduced to its last message. Each step
  — sending the package, the deployment queued and running, synchronization, data upgrade,
  installation, removal of previous versions — is kept with its start time, end time and duration,
  on on-premises targets too. The waits are recorded as well (another extension being published, the
  turn inside a folder), with how many times it was checked again, together with the account used,
  and the text ends with the total duration. Each entry is written as soon as its row finishes: a
  folder publish leaves one entry per app. In the details of a queue row the same steps can be read
  while the operation is still running.

**Job queue**
- One **Destination** column ("instance [tab]") replaces server/tenant and instance/environment; the
  column that repeated the same pair is gone, and "Error / Output" is now simply "Output". A row that
  has already been retried can no longer be retried again: "Retry unsuccessful" runs again only the
  latest attempt of each job.
- **When a publish waits** because another deployment is already running on the environment, the
  reason also says **who** is running it — or "not recorded" when the environment does not declare
  it, for example for a publish from VS Code.
- A brief network or service hiccup while waiting for a SaaS publish or uninstall no longer marks a
  still-running installation as failed: DYNAMO retries the status read instead of giving up.

**Other changes**
- The **AppSource catalog** button shows only on online tabs, where the catalog works.
- A handled error (a failed automatic save, say) stays visible in red in the status bar until it
  resolves or you close it with the new "×". Connection settings opened from a tab's right-click menu
  always change the tab you clicked. Setting the update window or scheduling an update also confirms
  success in a window.
- In the sessions, configuration, scheduled operations, app operations, license and web services
  windows, a long error shortens to a few lines and opens in full on a click.
- At startup the update notification waits for the initial tab to finish refreshing; "Update now"
  always shows the window with the release notes, even while other operations are running — the
  block applies only to the download.
- Adding or refreshing a server or tenant that fails shows the outcome window again instead of
  failing silently; a tenant named like an existing on-premises tab warns with its own window.
- In the tab header the "(+N hidden)" count stays clickable after turning on "Show all"; a tab with
  no links no longer says "0 links".

---

## 1.49.0 — AppSource catalog, web services and APIs, local history

**New features**
- **AppSource catalog**: every Business Central app published for the environment's market, already
  listed and filterable by name and publisher, with the full details of each one. You install them
  from there, or update them if they are already installed.
- **Web services and APIs** (new Development menu): what a target exposes over OData V4, API and
  SOAP — installed apps' APIs included — with ready addresses, fields, methods and sample request,
  response and error to paste into a technical document.
- **AL symbols**: from Extension Management you download the symbols of the apps installed on a
  target, from the public feeds or straight from the target, which also provides those of
  per-tenant extensions. From the Development menu, "Download Microsoft symbols" fetches from the
  public feeds the symbols of Microsoft apps for a localization and a version, with no target
  needed.
- **Local history**: the operations that change a target, started from this computer, are kept in a
  local log with the options chosen, the steps run and the error message, if any.
- **Links in the tab**: next to the targets, a tab with the websites, folders and network shares
  that belong to them — the customer's portal, the documentation, the package folder.

**Job queue**
- **Extension operations wait until the target is ready**: before any operation on an extension,
  DYNAMO checks that the online environment is not being updated and has no other deployment
  running — a colleague's, from VS Code or from inside Business Central —, and on a server that the
  instance service is running. If the target is busy the operation stays queued and starts on its
  own as soon as it frees up; "Start now" skips the wait.
- **Retry from the queue**: an unsuccessful row runs again with the options of the first attempt,
  without going back through the menu; "Retry unsuccessful" runs them all again at once.

**Targets**
- **Details card**: shows the open sessions and, on online environments, the running deployments —
  the two things to know before stopping a service or starting a publish. Next to the Business
  Central version, "What's new in …" opens Microsoft's release notes for that update, and the same
  next to the target version of the next one.

**Other changes**
- **Add tab** replaces "Add server" and "Add tenant", and offers a third type: a tab with no
  targets, made of links only. An on-premises tab now stays in the list even when the discovery
  finds no services.
- Links can be gathered into **groups**, which travel with the exported list.
- A new **Scheduled** outcome in the queue, for what the environment accepted but has not run yet,
  kept apart from *Skipped*, which will not happen.
- In Extension Management an app with an available update says **Update available** in the Status
  column.
- The column a grid is sorted by shows an arrow, and the activity queue always stays in arrival
  order.
- On start, with Business Central installed on the computer, the localhost tab is ready and realigns
  itself with the installed instances; opening the web client, the company used last is at the top
  of the list.

---

## 1.48.5 — scheduled operations and data upgrades

Online, an extension can now be published in the environment's update window, and a new
**Scheduled operations** window lists what will run later on its own — extensions waiting for the
update window or the next update, app updates, the next environment update — and cancels what
Business Central allows. In Extension Management a per-tenant extension with a new version already
scheduled says so, and the schedule can be removed from there. On premises, publishing no longer
fails when Business Central requires a data upgrade — for example after the previous version was
uninstalled with its data still there: the upgrade runs, or can be left for later with the new
**Upgrade data** command and the **Data upgrade** column of Extension Management. The toolbar now
adapts to the window width, and tabs show the target type with an icon.

---

## 1.48.4 — safer operations on production systems

A review of every operation that writes to Business Central tightened the points where a command
did more than its confirmation said. On premises, an extension that other installed extensions
depend on is no longer uninstalled — they are listed and must go first, as online — and
republishing the same version in ForceSync now puts those extensions back, with their data.
Confirmations name the real server or tenant of every target, the second ForceSync confirmation
starts on "No", an online environment is checked again right before it is deleted, and an imported
list is checked before it is used. Lists of extensions are easier to read, and the activity queue
keeps its colors in English too.

---

## 1.48.3 — report problems, simpler update checks

You can now report a problem or suggest something straight from the "?" menu or the About window:
both open a ready-to-fill form on this page. Checking for updates is now a simple on/off switch,
checked automatically every time the program starts, instead of a day count. The installer can
open DYNAMO automatically right after setup, with a checkbox on the last page. A few smaller
interface fixes round out the release.

---

## 1.48.2 — interface refinements

This release reorganizes a few commands and optimizes the layout in several areas of the
interface.

---

## 1.48.1 — toolbar follows the destination

The toolbar now shows only the buttons that make sense for the selected tab: service commands and
license stay OnPrem-only, a new Admin Center button opens the SaaS tenant portal, and a new Events
button opens an environment's event log. On an environment in the recycle bin, only restoring it
stays available until it comes back.

---

## 1.48.0 — first release

The first version published here, with the complete feature set of the program. Earlier versions
were not distributed.

---

Release notes for versions before 1.48.0 are available on request.
