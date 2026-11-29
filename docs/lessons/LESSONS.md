# Lessons learned (shared by every DevStore app)

Rules that came out of real mistakes in the apps. Read this before building or changing an app's screens, flow or
device links. Each lesson says what to do, then what went wrong without it. Newest lessons go at the end of their
section, with the app and date they came from.

How lessons get here: see [README.md](README.md).

## Back, Exit and leaving

- **Back goes one screen back.** It closes the top thing first (menu, dialog, sheet, page), then goes one step back
  in a flow. It never jumps somewhere unrelated. *(AutoTune, 2026-11-14: Back from a connect page dropped the user at
  the first question and lost what they had typed.)*
- **Back never throws work away without asking.** If Back would lose something that took time (a measurement, a long
  form), ask first, and say what is lost. With nothing to lose, just go back. *(AutoTune: Back during the third of
  three microphone readings silently cancelled all three.)*
- **The top screen owns Back.** When a screen covers another, its Back handler must win. Check the order handlers
  are registered in. *(AutoTune: Back on a full-screen measuring view moved the hidden screen underneath.)*
- **One key leaves a flow.** In a guided flow, Back steps back and one Exit key leaves. Never make two keys that do
  the same thing.
- **Leaving is the same whichever way you leave.** If Exit asks a question, so must Back at the first step and so
  must switching tabs. Better: save as you go, so leaving never needs a question, and put Discard on the item's own
  menu.
- **After cancel, return to where the key was pressed**, not to the start of the flow.
- **Write the Back rule into the app's `CLAUDE.md`** as a small table (where, what Back does) and test it by
  pressing Back on every screen, during every long task, and with every menu and dialog open.
- **Back walks back through the steps before it leaves the app.** Model the route as steps (tool, step) and let
  Back pop one; only the first screen leaves. *(SunLighn, 2026-11-15: Back closed overlays and then left, so on the
  map it felt like "minimise".)*

## What the app creates, it cleans up

- **Deleting a thing deletes what the app made for it.** If finishing a task quietly saved something (a preset, a
  profile, a rule, a setting on another device), deleting the task removes that too, and switches it off if it was in
  use. Only what the user saved by hand stays. Say in the delete question what goes. *(AutoTune: deleting a test left
  its EQ saved, switched on, and renamed "Your own bands".)*
- **Tie things together by id, never by name.** Names get renamed. *(AutoTune: renaming a test orphaned its saved
  EQ and made a duplicate.)*
- **Nothing is saved without the user seeing it happen.** If the app saves something for them, show it once where
  it happened ("saved as Car").
- **When moving from name links to id links, tie the old records once by name and write the id; never match by
  name again.** *(AutoTune, 2026-11-14: matching by name at every load would hand an old saved EQ to a new test
  that took a deleted test's name.)*
- **After a delete, nothing of the deleted thing stays on screen**: titles, graphs, "in use" labels, widgets,
  the other device.

## Names and words

- **One thing, one name, everywhere.** The same item must not be "Car" in one list, "Car · tuned (Run 1)" in another
  and "Your own bands" in a third.
- **Never name something by its date** or by a setting. When the user types no name, name it after what it is
  ("Car", then "Car 2").
- **One word per idea across the app.** Pick it (saved EQ, not profile / preset / saved EQ) and use it in every
  label, dialog and menu.
- **No jargon on the first screens.** A first-time user has not learned the app's words yet.
- **Say a thing once.** The same fact in the title, the status, the headline and the sentence is noise.

## Keys and signs

- **One sign, one meaning.** ">" opens a page. A down arrow unfolds in place. A key that acts at once has no
  arrow. Put this in the shared components so every screen follows.
  The same goes for control shapes: tabs, an either/or switch, filter chips and values (a slider, a pinch) must
  not share a look; keep a small table of shapes in the app's `CLAUDE.md`. *(SunLighn, 2026-11-14: one pill was
  used for all four, two rows of them stacked.)*
- **No repeated keys.** The recommended action appears once. Do not list it and also pin it.
- **A key that needs permission does its job once permission is given.** Do not make the user press twice.
- **A disabled key looks disabled.**
- **"Suggested" only where there is a choice.** Under the only key on a screen it says nothing.
- **A destructive key offers Undo or asks.** *(AutoTune, 2026-11-14: "Flat" wiped the EQ in one press.)*
- **Remove what does nothing useful.** Before adding a key, ask what the user can do with it that they cannot do
  already. *(AutoTune: a "Try it: with EQ / without" section duplicated the EQ's own on/off switch.)*
- **Simple and Advanced: Advanced only adds.** A key shown in Simple must not move or vanish in Advanced.
- **No decks inside decks, no folds inside folds.**
- **A tap never moves work that is already placed.** A tap may place what is missing; moving a placed thing takes
  a drag, or a press-and-hold that asks. *(SunLighn, 2026-11-14: the third tap on the map silently moved whichever
  point was nearer.)*
- **A mode the whole app is in is shown, not only written.** Give each mode and each tool a drawn icon (in the
  middle of its card, the words beneath), let the accent follow the mode, and change the colours with a circle
  that grows from the finger over a picture of the old screen, never a restart flash. Rewrite the palette object in
  place; only a theme change needs a restart. *(SunLighn, 2026-11-15: Sun / Moon was a word in a switch and the
  tools were numbers; the owner asked for icons and for the colours to follow sun and moon.)*
- **A dark screen is not a black screen.** Keep a night scene deep blue, the land clearly darker with a horizon
  line, a subject a silhouette with a lit edge, the one thing that matters the brightest, and words on a scene as
  text with a shadow, not dark pills. A view for planning can use a calm planning sky instead of the real one.
  *(SunLighn, 2026-11-15: sky, land and subject were all a few steps from black and the owner called the
  viewfinder unreadable.)*

## Flow

- **Count the presses to the first useful result** and cut them. Remember the last answers and offer "as last
  time" with a way to change.
- **Do not ask what you can work out.** Skip a question whose answer is already known.
- **Say what is about to happen before a long task** (how many steps, that the next one starts by itself), and
  start the next step by itself with a short countdown and a Pause.
- **Every dead end offers a way on.** "Nothing found" must come with what to check or another way to connect.
- **A screen with more than about five sections and nothing marked as the start is confusing.** Show only what is
  needed for the first step; reveal the rest when it becomes useful.
- **A finished task looks finished.** No "Continue" on something that is done, and it still looks done after the
  app restarts.
- **Lists show only what belongs to the current context.** Connected to one device, list that device's items
  only. *(AutoTune: on the PC the list offered the TV's results.)*
- **One container, one job.** When a card has grown tabs inside flows inside a scroller, stop adding to it: give
  the answer a sheet that can be pulled (peek, half, full) and give a view that needs the screen the whole screen.
  *(SunLighn, 2026-11-14: seven releases each added a feature to one bottom card until the viewfinder was the size
  of a stamp.)*
- **The headline is the answer, not the measurement.** The largest text on a result is what the user came for.
  *(SunLighn, 2026-11-14: the bearing was 24 sp bold; the time the user wanted was a list row.)*
- **A list that repeats itself is one row.** Seven days of "Stand 350 m ENE" are one row with a date range.
  *(SunLighn, 2026-11-15.)*
- **"Never" is an answer, and it comes with the nearest thing that works.** *(SunLighn, 2026-11-15: "never lines
  up" was a dead end; it now shows the closest the sun comes and a key that turns the line to meet it.)*
- **Every route ends on a screen that says what you can do next.** *(SunLighn, 2026-11-15: "Stand here" placed a
  pin and the owner was left on a map wondering "now what?". Every tool now ends on "Your shot": the moment, then
  Open the viewfinder, Save, Remind me, Directions.)*
- **Two tools are one tool if they start from the same thing; a tool earns its place by what it asks for first.**
  Give each tool its own input and its own kind of answer, and before merging two, write down what the merge loses.
  *(SunLighn, 2026-11-22: two tools that both started from a subject were folded into one in 3.6 and lost five
  things; the owner asked for the third tool back, and 3.24 returned it with a different input.)*
- **Two settings that fix each other are one input and one result.** Let one drive, show the other as its result, and
  let the user swap which (Auto / Fixed). Fold only what is rarely changed, and all of it, never half of what matters.
  *(SunLighn, 2026-11-22: the sun's height and the distance each had a slider though one decides the other, and half
  the settings were folded; the owner found it confusing and called the folded ones critical.)*
- **Say each thing once, where it first matters.** A short overview first (a sentence a card, no jargon), a which-mode
  comparison (what you give, what you get), a guide per mode with only its own steps, and the shared parts (the map, the
  result screen, a full-screen view) as their own guides, shown once the first time they matter, never stacked.
  *(SunLighn, 2026-11-22: every mode's guide repeated the same cards; the owner asked to split them and avoid repetition.)*
- **A setting that changes nothing the user can see is a bug, even when the sums use it.** Move each control and name
  what moved on screen; if nothing did, make it drive something visible or take it out. *(SunLighn, 2026-11-23: a lens
  range only renamed a focal length, and Auto distance read the same as Fixed; the owner: "the lens doesn't change
  anything".)*

- **A full-screen page laid over another screen does not stop Android drawing what is under it: hide what it covers.**
  Make the views under the top opaque page invisible (keep their layout) and show them again when it goes. *(SunLighn,
  2026-11-29: Settings became a page over Home over the live map; every animation drew three full screens a frame and the
  owner found the whole app laggy.)*

- **Every place that suggests something runs every check the others run on it.** When a new screen reuses an older
  screen's answer, list the checks the older one makes and share them in one function. *(SunLighn, 2026-11-29: the AI
  planner reused Find the spot's sums but not its water check, and suggested standing in the sea.)*

- **A key that shares "this" shares exactly this.** Name what a share or send key acts on, and pass only that. *(SunLighn,
  2026-11-29: "Send the trip" and the trip's picture sent every saved shot.)*
- **A picture shared out must mean something to someone who has never seen the app.** Show real things and say in words
  what it is; no private symbols. *(SunLighn, 2026-11-29: a trip card drew each shot as a block, a line and a dot.)*

## Links between devices (phone, TV, PC)

- **Stop reaches the other side.** When the user stops on one device, the other stops playing or working.
- **When one side disappears, the other stops** and releases anything it was holding.
- **A dropped link says "connection lost"**, never a guess about something else (volume, permissions).
- **Both sides must notice a dead link**: a ping, an answer, and a silence timeout. A write that "succeeds" proves
  nothing.
- **A send that failed is reported.** Do not log or show "sent" when the link was closed.
- **Keep the screen on during long tasks** the user is not touching.
- **Short pairing codes need a limit on wrong tries** across all connections, not a pause per connection.
- **Announce again when the network changes**, and show the port when it is not the default.
- **Serialise reconnects** (one lock), or the page, the retry loop and the widget cut each other off.
- **Stay compatible both ways**: unknown messages are ignored, new abilities are announced, old ones keep working.

## How to audit an app (so these are caught before the owner finds them)

- **Run the real screens**, do not judge from code alone. If there is no device, build a harness that renders
  them and takes taps.
- **Walk every mode** (Simple and Advanced), **open every fold**, press every key.
- **Do the destructive things**: delete, rename, discard, cancel halfway, close and reopen the app. Then look at
  every other screen for leftovers.
- **Press Back everywhere**, especially during long tasks.
- **Walk it as someone who has never seen it**: what do they read first, what do they press, where do they stop?
- **For each key ask**: does the label say what it does, is it needed, is it where you would look?
- **Write findings in the repo** (an `AUDIT-<date>.md`) and mark each one done with its version.
- **Render test pictures at a phone's density.** Robolectric draws 1 pixel per dp by default, so a 1080 px
  picture shows the screen three times too small to judge; add `qualifiers = "w360dp-h780dp-xxhdpi"` to `@Config`.
  *(SunLighn, 2026-11-14.)*
- **Robolectric's `idle()` runs a short animation to its end.** To test or picture a transition half way, act on
  the view without idling (`performClick()`, then look), and end the animation by hand before the next picture.
  *(SunLighn, 2026-11-15.)*
- **Size a pager's pages while measuring, never from onSizeChanged, and treat a blank test picture as a bug.**
  Assert a page's width and its words' size after a real layout. *(SunLighn, 2026-11-15: the tutorial's test
  picture was empty for weeks and was written off as a test quirk; the owner then saw the same empty pages on the
  phone.)*
- **Test the screens on someone who knows nothing, before the owner does.** Give a small model (Haiku) only the
  pictures of the real screens and one neutral line on how each was reached; no code, no docs. Ask what each is for,
  what it would press, and where it would give up. Then tell it what the app does and ask what the app should have
  said itself. *(SunLighn, 2026-11-15: 2.0.0 looked finished and the tester gave up at the viewfinder: five
  unlabelled icons and a word, "the line", that was never introduced.)*

- **A test proves the very view the owner named, not a neighbour that shows the same idea.** When two screens share a
  feature, assert on the one asked for. *(SunLighn, 2026-11-29: "both sun and moon on Now's timeline" went onto another
  screen's chart; the test read Now's text, which did show both, and passed.)*

## Working with Claude on an app

- **Compile and run all tests before pushing to `main`.** The push is the release.
- **Run one Gradle command at a time**; two at once corrupt the build cache.
- **Time a wait on screen by the UI's own clock** (its delays or frame time), not the wall clock, so it behaves
  the same in a test harness and on a device. *(AutoTune, 2026-11-14: "offer the address after 6 s" never fired in
  the harness.)*
- **Keep docs true**: when a flow, a key or a default changes, the app's `CLAUDE.md`, flow notes and store
  screenshots change in the same release.
- **Owner decisions are recorded with their date** in `CLAUDE.md`, so a later audit does not undo them.
- **Never change the layout from inside a layout pass.** Post the change (`view.post(...)`) and skip a rebuild
  when nothing changed. *(SunLighn, 2026-11-15: a layout-change listener rebuilt the Home screen while the map was
  laid out; the new cards kept a size of zero and the test picture was blank.)*
- **When Maven Central answers 429 in a cloud container, use Google's mirror of it, locally.** A
  `~/.gradle/init.d/mirror.gradle` (never committed) puts `https://maven-central.storage-download.googleapis.com/maven2/`
  first in `pluginManagement` and `dependencyResolutionManagement`, and sets the test task's
  `robolectric.dependency.repo.url` to it: Robolectric fetches its Android jar at test time by itself. *(SunLighn,
  2026-11-22: the build passed and every screen test failed with "Failed to fetch maven artifact".)*
- **On Android 11 and later, declare the system services you look for in the manifest's `<queries>`.** Text-to-speech
  (`android.intent.action.TTS_SERVICE`) finds no engine without it and fails quietly; declare the speech intent too.
  *(SunLighn 4.5, 2026-11-29: caught while adding Read aloud, before release.)*
- **In a screen test, wait for a key's own full label, not words it shares with a sentence.** A "contains" search for
  "Save the trip" matched the note "nothing is saved until Save the trip" while work was still running, so the test failed
  only on a slow machine. *(SunLighn, 2026-11-28)*
- **A function that copies a record copies every field, and a test reads each one back.** Fields added later are the
  ones a hand-written copy forgets. *(SunLighn, 2026-11-28: `addShot` never copied the mode a shot was made in, so
  "a saved shot reopens where it was made" had never worked; found only when a new feature saved shots too.)*
- **When the app draws its own day and night, give every text field the app's text colours.** An activity on Android's
  dark theme writes white in a field left alone: white on white in a light dialog. *(SunLighn 4.8, 2026-11-29: in several
  places.)*
- **Inside a dialog, use a system list, and make switches restyle themselves.** A list the app draws in its own screen opens
  behind the dialog, and nothing rebuilds a dialog to show a switch's new choice. *(SunLighn 4.8, 2026-11-29.)*
- **A number from a model that the app's sums depend on is shown with its source and can be corrected.** Ask the model
  whether it is sure, say "estimate" on screen, and let the owner type the real value; the sums follow. *(SunLighn 4.7,
  2026-11-29: Claude gave 235 m for a 126 m tower and the planned spot was twice too far.)*
- **Let the model choose and let the app's own tested code answer the facts.** When an LLM plans something the app can
  compute (times, places, sizes), ask the model only for what it knows (names, taste, what the words mean), run every
  fact through the app's code, and drop, with its reason, whatever does not hold. *(SunLighn 4.1, 2026-11-28: the AI
  planner asks Claude for landmarks and how to shoot them; every sun and moon time comes from Find the spot's sums.)*
