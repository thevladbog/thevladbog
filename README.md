<img align="right" width="82" alt="Vlad’s koi crest" src="https://raw.githubusercontent.com/thevladbog/thevladbog/main/assets/v-b-tech-crest.png" />

# Vlad Bogatyrev

**Product Engineer at Yandex · Founder of [Markiro](https://us.markiro.app/)**

I used to plan bottling runs at a winery. Now I build software that keeps production lines moving when the Wi-Fi drops.

[Try the US demo](https://demo.us.markiro.app/) · [Browse the code](https://github.com/thevladbog/markiro) · [LinkedIn](https://www.linkedin.com/in/thevladbog/) · [Email](mailto:vladislav.bogatyrev@gmail.com)

## Markiro

Two manufacturers use Markiro to scan items into cases, group cases onto pallets and print labels. Each workstation stores scans locally in SQLite and syncs when the connection returns.

The US demo lets you trace a batch of apples to the shipments that contain it. It uses sample records and requires no sign-up.

### How full is this case?

Suppose an operator has scanned **37 of 120 items**. The [React workstation](https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/station/src/ui/work/BoxFillInstrument.tsx#L46-L62) shows the count and groups items in pairs across 60 cells. On the [Android handheld](https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/handheld/app/src/main/kotlin/app/markiro/handheld/feature/work/BoxFill.kt#L38-L64), a grid that dense is hard to read, so I show a large **37 / 120** instead. [Kotlin tests](https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/handheld/app/src/test/kotlin/app/markiro/handheld/feature/work/BoxFillTest.kt#L9-L39) check when to switch layouts.

## At Yandex

I own the React and TypeScript frontend for four workplace products. About 150 inspectors use my tablet app. It keeps their reports safe through network outages and page reloads.

I also led development of a procurement and inventory system. We went from a spreadsheet prototype to a React admin console, a tablet PWA and a Python API built with FastAPI in **103 days**. I defined the API contracts, used Codex and Claude Code to build and test features in parallel, and reviewed the changes before release.

## More code

- [Puntiro](https://github.com/thevladbog/puntiro) · Accessible React components and kiosk patterns for a shipping label platform. Includes Storybook examples and visual regression tests.
- [Scanio](https://github.com/thevladbog/scanio) · A Windows tool for diagnosing barcode scanner input. Inspect raw serial data or test a scanner in keyboard mode.
