<p align="center"><picture>
  <source media="(max-width: 640px)" srcset="./assets/profile/vlad-compact.svg" />
  <img src="./assets/profile/vlad-bogatyrev.svg" width="100%" alt="Vlad Bogatyrev · Product Engineer at Yandex · Founder of Markiro · Former winemaker" />
</picture></p>

<p align="center">
  <a href="https://demo.us.markiro.app/"><img alt="Markiro US demo" height="36" src="./assets/profile/demo.svg" /></a> <a href="https://github.com/thevladbog/markiro"><img alt="Source code" height="36" src="./assets/profile/code.svg" /></a> <a href="https://www.linkedin.com/in/thevladbog/"><img alt="LinkedIn" height="36" src="./assets/profile/linkedin.svg" /></a> <a href="mailto:vladislav.bogatyrev@gmail.com"><img alt="Email Vlad" height="36" src="./assets/profile/email.svg" /></a>
</p>

<p align="center"><em>I used to plan bottling runs. Now I build software that keeps them moving when the Wi-Fi drops.</em></p>

<h2><img src="./assets/projects/markiro.svg" alt="" width="31" align="absmiddle" />&nbsp; <a href="https://github.com/thevladbog/markiro">Markiro</a></h2>

Two manufacturers use Markiro to scan items into cases, group cases onto pallets and print labels. Each workstation saves scans locally in SQLite and syncs when the connection returns.

<p><img alt="React" src="https://img.shields.io/badge/React-111827?style=flat-square&amp;logo=react&amp;logoColor=EBC26E" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111827?style=flat-square&amp;logo=typescript&amp;logoColor=EBC26E" /> <img alt="Tauri" src="https://img.shields.io/badge/Tauri-111827?style=flat-square&amp;logo=tauri&amp;logoColor=EBC26E" /> <img alt="Rust" src="https://img.shields.io/badge/Rust-111827?style=flat-square&amp;logo=rust&amp;logoColor=EBC26E" /> <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-111827?style=flat-square&amp;logo=kotlin&amp;logoColor=EBC26E" /> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-111827?style=flat-square&amp;logo=nestjs&amp;logoColor=EBC26E" /> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-111827?style=flat-square&amp;logo=postgresql&amp;logoColor=EBC26E" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-111827?style=flat-square&amp;logo=sqlite&amp;logoColor=EBC26E" /></p>

<table>
  <tr>
    <td width="48%" valign="top">
      <a href="https://demo.us.markiro.app/"><img src="./assets/profile/markiro-trace.png" width="100%" alt="US demo showing two incoming lots of apples traced to a shipment of 100 cases" /></a>
      <br /><strong><a href="https://demo.us.markiro.app/">Trace a shipment ↗</a></strong><br />
      <sub>US demo · Sample records · No sign-up</sub>
    </td>
    <td width="52%" valign="top">
      <a href="./assets/profile/station.webp"><img src="./assets/profile/station.webp" width="100%" alt="Markiro Standalone demo on a cider line. The operator has scanned 8 of 16 bottles into the open case." /></a>
      <br /><strong><a href="./assets/profile/station.webp">Packing station ↗</a></strong><br />
      <sub>Markiro Standalone · 8 of 16 bottles packed</sub>
    </td>
  </tr>
</table>

### How full is this case?

On the workstation, each scan raises the fill level and updates the number of bottles left to pack. On Android, I highlight the next empty slot in a grid. For cases that hold more than 60 items, I switch to a large counter.

<img width="100%" alt="The workstation shows a half-full case with 8 bottles left to pack. The Android handheld shows 8 filled squares and outlines the ninth." src="./assets/profile/case-counter.svg" />

<p align="center"><a href="https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/standalone/src/floor/work/WorkInstruments.tsx#L219-L269">React UI</a> &nbsp;·&nbsp; <a href="https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/standalone/src/floor/work/CartonFill.tsx#L3-L36">Carton SVG</a> &nbsp;·&nbsp; <a href="https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/handheld/app/src/main/kotlin/app/markiro/handheld/feature/work/BoxFill.kt#L38-L84">Android UI</a> &nbsp;·&nbsp; <a href="https://github.com/thevladbog/markiro/blob/dd63cce3a6c6eda630f678886d2f3c9eec7d0fc6/apps/handheld/app/src/test/kotlin/app/markiro/handheld/feature/work/BoxFillTest.kt#L9-L39">Kotlin tests</a></p>

## At Yandex

<p><img src="./assets/profile/yandex-work.svg" width="100%" alt="Four workplace products, about 150 regular inspectors, 103 days from prototype to launch for the inventory system" /></p>

I own the React and TypeScript frontend for four workplace products. The inspection app saves reports through network outages and page reloads, so inspectors can finish a round without losing their notes.

I led development of a **procurement and inventory system** from a spreadsheet prototype to a React admin console, a tablet PWA and a FastAPI backend in 103 days. I defined the API contracts, used **Codex and Claude Code** to build and test features in parallel, and reviewed the changes before release.

<p><img alt="Python" src="https://img.shields.io/badge/Python-111827?style=flat-square&amp;logo=python&amp;logoColor=EBC26E" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-111827?style=flat-square&amp;logo=fastapi&amp;logoColor=EBC26E" /> <img alt="OpenAPI" src="https://img.shields.io/badge/OpenAPI-111827?style=flat-square&amp;logo=openapi&amp;logoColor=EBC26E" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-111827?style=flat-square&amp;logo=docker&amp;logoColor=EBC26E" /> <img alt="Storybook" src="https://img.shields.io/badge/Storybook-111827?style=flat-square&amp;logo=storybook&amp;logoColor=EBC26E" /> <img alt="Playwright" src="https://img.shields.io/badge/Playwright-111827?style=flat-square&amp;logo=playwright&amp;logoColor=EBC26E" /></p>

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/puntiro-dark.svg" /><img alt="" width="30" align="absmiddle" src="./assets/projects/puntiro.svg" /></picture>&nbsp; <a href="https://github.com/thevladbog/puntiro">Puntiro</a></h3>
      <p>Accessible React components and kiosk patterns for a shipping label platform. Includes visual regression tests.</p>
      <p><img alt="React" src="https://img.shields.io/badge/React-111827?style=flat-square&amp;logo=react&amp;logoColor=EBC26E" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111827?style=flat-square&amp;logo=typescript&amp;logoColor=EBC26E" /> <img alt="Storybook" src="https://img.shields.io/badge/Storybook-111827?style=flat-square&amp;logo=storybook&amp;logoColor=EBC26E" /></p>
    </td>
    <td width="50%" valign="top">
      <h3><img src="./assets/projects/scanio.png" width="30" alt="" align="absmiddle" />&nbsp; <a href="https://github.com/thevladbog/scanio">Scanio</a></h3>
      <p>A Windows tool to see exactly what a barcode scanner sends. Inspect raw serial data or test keyboard input.</p>
      <p><img alt="C#" src="https://img.shields.io/badge/C%23-111827?style=flat-square&amp;logo=dotnet&amp;logoColor=EBC26E" /> <img alt=".NET" src="https://img.shields.io/badge/.NET-111827?style=flat-square&amp;logo=dotnet&amp;logoColor=EBC26E" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-111827?style=flat-square&amp;logo=sqlite&amp;logoColor=EBC26E" /></p>
    </td>
  </tr>
</table>

<p align="center"><a href="https://us.markiro.app/">Markiro US</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/thevladbog/">LinkedIn</a> &nbsp;·&nbsp; <a href="mailto:vladislav.bogatyrev@gmail.com">vladislav.bogatyrev@gmail.com</a></p>
