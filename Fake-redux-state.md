Fake redux state is a way to get information stored in Redux. This shares some behavior with "Once" [trap](addon.tab.traps), but not quite the same. It is only available in userscripts. Fake redux state is read-only; you cannot modify them.

# Example
[move-your-cat](https://github.com/ScratchAddons/ScratchAddons/tree/b2cc9313c1b1a931ed093aad80ac3c39391e4084/addons/move-your-cat) addon uses `fakestatechanged` event to listen to changes to locale setting.

# Difference between Once trap and Fake redux state
State stored by fake redux state is accessible by `addon.tab.traps.onceValues` just like other Once traps. However, there are some difference between those:

- Traps trap real object. Fake redux state does not trap real redux; it re-constructs the redux object structure.
- "Once" traps do not emit second event for its modification, but modification to the real state emits event.

# Redux structure
Here is the redux structure. Unavailable attributes are omitted.

## fakeLocaleState
- locale
- messages

## fakeGUIState
- projectState.loadingState
- projectState.projectId
- projectState.projectData
- projectChanged
- fontsLoaded
- mode.isPlayerOnly
- vmStatus.isStarted
- timeout.autoSaveTimeoutId
- projectTitle

## fakeWWWState
- session
- permissions
- navigation.accountNavOpen
- navigation.registrationOpen
- navigation.useScratch3Registration
- messageCount.messageCount

# How to obtain Fake Redux State
Use `addon.tab.traps.onceValues`; e.g. `addon.tab.traps.fakeWWWState.messageCount.messageCount`

# fakestatechanged event
`fakestatechanged` event is dispatched when the fake state may be changed. **Note that this does not guarantee that it's actually changed, so make sure to check `e.prev !== e.next`.**

`fakestatechanged` is an event of `addon.tab.traps`, so you listen to it like `addon.tab.traps.addEventListener("fakestatechanged", e => {})`

The callback can accept one argument, which is CustomEvent with following attributes:
- `reducerOrigin`: where the reducer came from, e.g. `gui`/`www`
- `path`: path of the modified state (as an array), such as `["mode", "isPlayerOnly"]`
- `prev`: previous value of the state.
- `next`: next value of the state.