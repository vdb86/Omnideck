# Release notes

What changed in each version of [Omnideck](https://play.google.com/store/apps/details?id=com.omnideck.app), newest first. The same text as the app's What's new page.

## 3.5.1

- The Action wheel of a floating button keeps its layout near a screen edge, also when the button is snapped. A ring that does not fit becomes one arc round the button, with its actions in the same order (the icons get a little smaller when there is not enough room), instead of scattering the ones that did not fit. The wheel editor has a new Preview to see the wheel as a button snapped to the bottom edge or in a corner opens it.
- Your own Action wheel layouts for a snapped button (Pro): in the wheel editor, set When snapped to My layouts and arrange one layout along an edge and one for a corner, each with its own icon size and spacing (they start as a copy of the automatic arcs). The edge layout is used when the whole half wheel fits next to the button, the corner one otherwise, mirrored on the other edges and corners.
- Clear all actions in the Action wheel editor empties every slot of the wheel at once (after a confirmation). While you edit a snapped layout, it clears only that layout.

## 3.5

- Floating buttons no longer creep up or sideways after turning the phone: turning it back always returns a button exactly to where you put it.
- Let taps through (Pro): a tap on a floating button or an edge strip can go to the app below while swipes keep working - set it as the Tap action, or only in the apps you pick. Needs the accessibility service.
- Per-app behaviour for the button and Edge swipe (Pro): pick apps separately for each behaviour and see every app's behaviour on one page. Edge swipe can now also let touches through in the apps you pick.
- Floating buttons on the lock screen (Pro): show a button everywhere, only on the lock screen or only when unlocked, and give it its own look and gestures there. Opening the Deck or an app asks you to unlock first. Needs the accessibility service.
- Widgets panel (Pro): full-screen pages of widgets, over the lock screen or any app - open it with a button or edge gesture, an Omnideck action, Bottom notifications or an automation app, or every time the screen turns on. Swipe between pages; a widget that opens an app asks you to unlock first.
- Media volume and Brightness sliders for the Action wheel (Pro): rest your finger on one and slide up or down to adjust it in the same swipe, or lift on it to adjust it on screen. Its hold time and what happens with adaptive brightness are in the wheel editor.
- The Widgets panel now shows list widgets, like a calendar's agenda, up to date as soon as it opens.

## 3.4

- More floating buttons (Pro): add up to four more buttons, each with its own look, position, gestures, Action wheel and settings. A new button starts with Button 1's look, next to it.
- Show app names (Pro): names under the icons in the Deck, on one or two lines and in the size you choose, per Deck. Folders can now be named too (Edit on a folder in edit mode).
- Add action never lets you pick more than fits on the page. When it is full, add a row or a column right there and keep adding (Pro).
- Vibrate when a swipe runs (Pro): a new switch for edge swipes, per edge pair.
- Edge swipe with only one edge on: its gestures and Action wheel are now that edge's own - adding apps to the right wheel no longer puts them on the left one too.
- The album cover on the floating button now follows track changes again, also when the button was hidden or the phone was just unlocked.
- Making a page's grid bigger (Add action, the page manager or the default rows / columns) no longer rearranges its icons, folders or widgets - you just get the new empty row or column.
- Several Pro features are now free, including Backup & restore, home-screen icons and Deck position.
- Lock position for each floating button: holding it no longer picks it up, so a swipe or the Action wheel can't move it by accident. Or keep it movable and choose how long you hold before it lets you drag it.

## 3.3

- Multiple Decks (Pro): up to five Decks, each with its own pages. Decks 2-5 use Deck 1's settings until you change one for that Deck. Any Open Deck gesture or wheel slot chooses which Deck it opens.
- Edge swipe pairs (Pro): add up to four more left/right pairs of edge strips, each with its own touch areas, gestures, Action wheel and settings.
- The Triggers tab is split into Button, Edge swipe and Icons, and Swipe-through and Automatic behaviour are now set separately for the button and for each edge pair. Edge strips can also hide in landscape and let touches through in fullscreen apps.
- Launcher icons for every Deck (Pro): each Deck can have its own left and right home-screen icon, and any icon can show / hide its Deck instead of only opening it.
- Lock position (Pro): a new switch in Deck position stops the Deck from being picked up and moved by accident, also when it is pinned.

## 3.2

- Edge swipe: give each strip its own touch area (position and width), and tap a strip to run an action or open the Action wheel. The Action wheel can also open at a fixed spot instead of where you touch, and has a new Opacity setting.
- A floating button snapped to the bottom edge now stays above the navigation bar instead of behind it.

## 3.1

- New Web search action: type a search with the keyboard already open, pick from your recent searches or the search engine's suggestions as you type, and the results open in your browser. Choose the engine per action - Google, DuckDuckGo, Bing, Brave Search, Ecosia, Qwant, Yahoo, Naver, Yandex, Seznam or Baidu - with a default in Settings > General, and pick the browser per action too. Typing a web address offers to open it directly.

## 3.0

- New HTTP tab in Add action: save web requests and Wake-on-LAN packets, then run them from the Deck, a gesture or the Action wheel. Import a cURL command, test before saving, and show the result as a toast, notification, dialog or full-screen window.
- HTTP requests can use variables: write {{name}} to put in a fixed value, to be asked for a text, number, password, date, time, colour or a choice when the request runs, or to switch between values on each run.
- Websites can fetch the site's own icon.
- New Library in Settings > General: edit, duplicate or delete your saved texts, HTTP requests and websites without going through Add action.
- Edge swipe: give each strip its own actions, or let both share one set with Mirror, for directional gestures and the Action wheel.
- Per-app trigger rules can now pick any installed app, system apps included.
- Restore now checks the file before touching anything: a file from another app, or from a newer Omnideck, is refused and your settings stay as they were.
- Bottom notifications can now run Omnideck actions from its gestures: pick any Omnideck action there, give it a name and an icon, and Omnideck runs it.
- Contact actions now find the same person after a restore or on a new phone.
- Uses much less memory while running in the background.

## 2.9.1

- Smoother show and hide animations for the floating button.

## 2.9

- Added the Action wheel: swipe from the floating button or a screen edge to open a wheel of actions around your finger, slide onto one and lift to run it.
- Set up the wheel in its own editor: pick actions, icons and names, and long press an action to move it.
- Save texts in the new Text tab of Add action and paste them into the field you're typing in, from the Deck, a gesture or the Action wheel.
- The floating button can show the cover of what's playing, or an animation: Record, Tape, CD, Equalizer, Pulse, Notes, Wave or Ticker.
- The floating button now animates when it shows and hides, with the same 36 animations as the Deck and its own speed.
- Add action now marks the activities other apps can't open, and a Test button tries an activity or intent before you add it.
- "Button gestures" and "Directional swipes" are now both called Directional gestures.
- Swipe-through launch and long swipes now work together: slow down between the short and the long distance to open the Deck, or keep going and stop to run the long action.
- Long swipes respond faster: a slow swipe runs the long action as soon as you stop.
- The icon under your finger is highlighted more clearly during swipe-through.
- The Deck no longer closes by itself while your finger is still sliding over it.
- Swipe-through launch moved to the Triggers tab.

## 2.8

- Added Material You support.
- Swipe-through launch: when a swipe opens the Deck, keep your finger down, slide onto an item and lift to open it.
- The Deck can now open centred on your finger.
- Added an adjustable hold time for long swipes.
- New system actions: Previous app, Assistant, Power menu, Auto-rotate, Screen timeout and Adaptive brightness.
- Per-app trigger rules can now include the home screen.
- A second finger touching the edge strip or the floating button no longer sets it off.

## 2.7.1

- Improved display on tablets.

## 2.7

- Added translations for multiple languages. If something reads wrong in your language, please report it.

## 2.6

- Added update checker.
- Added changelog.
- Improved a couple of pages for smaller phones.
- Added support for choosing default icon pack.

## 2.5

- New panel - App index: a rail you slide down to jump to a letter, showing every app that starts with it.
- New panel - Contacts: the same rail for people, opening on your favourites, with call, message, email and app actions per contact.
- The contacts picker has been reworked, with a lot of improvements.
- Vertical scroll mode.
- Continuous scroll mode, with an endless option.
- 43 page transition animations.
- Animation speed control, from 0.5x to 2x.
- Option to remove the system warning message about Omnideck displaying over other apps.

## 2.4.3

- Removed the 0.1 opacity limit, so full transparency is now possible.
- Some sliders have higher precision.

## 2.4.2

- Fixed the custom icon flashing bug.
- Fixed the widget flashing bug.
- Converted the vertical popup position from % to dp.
- Added - and + to the widget content size slider.

## 2.4.1

- Added show / hide popup, mostly for use with pinned popups.

## 2.4

- Small bug fixes and performance improvements.

## 2.3

- 5 directional swipes for the handles, and 8 for the button.
- Short and long swipes.
- Visual configurators for both the 5 and 8 directional layouts.
- Improved action picker.
- Completely rewritten widget rendering - widgets look much better now.
- Manual zoom control for widgets.
- Deeplinks and dynamic shortcuts.

## 2.2

- Pin the popup and it stays on screen until you fling it away.
- Press and hold the popup to move it somewhere else.
- Improved app icon detection.

## 2.1

- New popup animations.
- New folder animations.
- Small fixes and improvements.

## 2.0

- More animations.
- 70+ themes.
- Further improved inner links and shortcuts.
- Additional improvements and fixes.

## 1.9

- 50+ animations for the button.
- Several new animations for the popup.
- More customization for the button, popup and toolbar.
- Button gestures.
- If you own Bottom notifications, an Omnideck button gesture can open its shade.

## 1.8

- Switched to shape options instead of hardcoded shapes.
- Snap to edge, fling to snap, and remembered snap position.
- Per-app trigger behavior (needs usage access permission).
- Fullscreen behavior and hide in landscape.
- Settings divided into tabs.
- Better screen rotation handling.
- Fixed the backup / restore bug, the flashing icons bug and the add button bug.

## 1.7

- Action pages and widget pages are finally combined - both can live on the same page.
- Improved placement logic and animation.
- Editing no longer needs a long press: in edit mode, just touch an element to edit it.
- Better inner link detection.
- Fixed a bug that sometimes produced lower quality icons.
- Improved the page swipe animation.
- Adding is much simpler: add an action, folder, widget or a new page.

## 1.6

- Improved the flow for adding widgets.
- Added button background animation.
- Attempted to fix the flashing icon issue on Honor devices.

## 1.5

- Improved in-app wording.

## 1.4

- Updated target API requirements per a Google Play notification.

## 1.2

- Initial release.
