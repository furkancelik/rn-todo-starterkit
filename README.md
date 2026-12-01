# React Native Todo List Starterkit

**English** · [Türkçe](README.tr.md)

A small iOS todo list app I wrote in May 2016 while learning React Native 0.25.

> **Status:** Archived. Learning project from 2016, kept for reference; no longer maintained.

The name says starter kit, but the code is a single todo list app with add, edit and delete
screens, built on `NavigatorIOS`, `ListView` and the `tcomb-form-native` form library. The UI
text is in Turkish. The items live in the first screen's component state, so they are lost when
the app reloads.

## Features
- List screen (`ListView`) that starts with three sample items; done items are greyed out and struck through.
- "Yeni Liste Oluştur" (new item) screen with a text field and a "Yapıldı mı?" (done?) switch.
- Tap an item to edit it on a pre-filled form.
- Long-press an item for an alert with "Düzenle" (edit) and "Sil" (delete).
- iOS only: `index.android.js` is still the React Native template.

## Tech stack
- React Native 0.25 (`^0.25.1`), React 0.14 (`^0.14.8`)
- `NavigatorIOS`, `ListView`
- `tcomb-form-native` (used in the code but missing from `package.json`, see below)

## Project structure
```text
index.ios.js              # entry: NavigatorIOS with Main as the first screen
index.android.js          # untouched React Native template
app/
├── style.js              # shared StyleSheet
└── Components/
    ├── Main.js           # list screen: keeps the items in state, add / edit / delete handlers
    ├── ListItem.js       # ListView rows: tap = edit, long press = edit / delete alert
    ├── NewList.js        # new item form
    ├── ListDetail.js     # edit form
    ├── MainPage.js       # unused navigation experiment
    └── PageOne.js        # unused navigation experiment
```

## Running locally
```bash
npm install
react-native run-ios
```

`app/Components/NewList.js` and `app/Components/ListDetail.js` also require `tcomb-form-native`,
which is not listed in `package.json`, so it has to be installed separately.

> Written for React Native 0.25 (React 0.14) in 2016; it will likely need updates to run on current versions.

## Related projects
- [rn-acs](https://github.com/furkancelik/rn-acs) — React Native 0.35 sample with an Action – Components – Store structure (2016)
- [TotoListApp](https://github.com/furkancelik/TotoListApp) — `ListView` vs `FlatList` with MobX stores and pagination (2017)
- [react-native-map-clustering-example](https://github.com/furkancelik/react-native-map-clustering-example) — map marker clustering with react-native-maps and supercluster (2017)
- [react-native-email-tag-input](https://github.com/furkancelik/react-native-email-tag-input) — React Native email input with tag chips (2024)
