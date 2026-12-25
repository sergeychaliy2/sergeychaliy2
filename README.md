<a href="https://sergeychaliy2.github.io/?lang=en">
  <picture>
    <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="./assets/skyline-mobile.svg#still">
    <source media="(max-width: 640px)" srcset="./assets/skyline-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/skyline.svg#still">
    <img src="./assets/skyline.svg" width="100%" alt="Sergey Chaliy — Unity and XR developer. Backend, mobile and AI. Open my portfolio.">
  </picture>
</a>

<p align="center">
  <strong><a href="https://sergeychaliy2.github.io/?lang=en">Portfolio</a></strong> ·
  <a href="https://sergeychaliy2.github.io/?lang=ru" title="Портфолио на русском">RU</a> ·
  <a href="https://t.me/russianew_s">Telegram</a> ·
  <a href="https://www.linkedin.com/in/sergey-chaliy-b77510327/">LinkedIn</a> ·
  <a href="mailto:sergeyviarovich@gmail.com">Email</a>
</p>

I’ve been building **games and XR simulators with Unity and C#** since 2020. I lead XR development for industrial training and build the **backend services**, web dashboards and mobile apps that support it.

<p align="center">
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Formula+X"><img src="./assets/formula-x.webp" width="28.6%" alt="Formula X — racing simulator with custom vehicle physics"></a>
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Dubai+Map"><img src="./assets/dubai-mr.webp" width="38.1%" alt="Dubai — interactive mixed reality map for HoloLens"></a>
  <a href="https://sergeychaliy2.github.io/fruit-merge/"><img src="./assets/fruit-merge.webp" width="28.6%" alt="Play Fruit Merge in your browser"></a>
</p>

## <img src="./assets/unity-xr.svg" width="28" height="28" align="absmiddle" alt=""> Unity & XR

In [Formula X](https://sergeychaliy2.github.io/projects.html?lang=en&q=Formula+X), I worked on vehicle physics and steering wheel input. In [Dubai Mixed Reality](https://sergeychaliy2.github.io/projects.html?lang=en&q=Dubai+Map), I used spatial anchors to keep a city map fixed in place as visitors walked around it.

<p align="center">
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Special+Forces"><img src="./assets/special-forces.webp" width="26.9%" alt="Special Forces training in VR"></a>
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Environmental+Awareness"><img src="./assets/environment.webp" width="32.6%" alt="Environmental Awareness driving experience"></a>
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Mars+Hope"><img src="./assets/mars.webp" width="35.8%" alt="UAE Mars Hope mission simulation"></a>
</p>

- **Training simulators.** I built VR exercises for a UAE training academy, including [fire truck operation](https://sergeychaliy2.github.io/projects.html?lang=en&q=Firefighting+Truck) and [equipment repair](https://sergeychaliy2.github.io/projects.html?lang=en&q=Industrial+Repairing). On an industrial [digital twin](https://sergeychaliy2.github.io/projects.html?lang=en&q=Chemical+Plant), I connected BIM geometry to live process data over REST.
- **[Multiplayer VR](https://github.com/sergeychaliy2/vr-twin-multiplayer).** My Unity 6 project lets a group share a scene on a local network. Mirror synchronizes head and hand poses. Each headset keeps control of its own camera and tracking.
- **[NexusBuildPro](https://github.com/sergeychaliy2/Custom_Profiler_Builder).** I built a Unity Editor extension that validates assets, manages platform profiles and records how long each build step takes.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/results.svg#still">
  <img src="./assets/results.svg" width="100%" alt="Quest 3 at 72 FPS. One to two days per VR training scenario. Mobile cold start time reduced by 40%.">
</picture>

<details>
<summary><strong>What changed in each project</strong></summary>

- **72 FPS on Quest 3.** I profiled an industrial BIM scene on the headset, simplified meshes, repacked textures and cut draw calls. On a separate set of XR scenes, I improved frame rate by 35% with LOD, occlusion culling, batching and GPU instancing.
- **1–2 days per scenario.** A new training case used to take about a week of developer time. I built a scenario editor in Unity so process engineers could assemble and revise the steps themselves.
- **40% shorter cold starts.** On an Android project, I deferred resource loading, split assets into expansion files and used ProGuard to shrink the build.

</details>

## <img src="./assets/backend.svg" width="28" height="28" align="absmiddle" alt=""> Backend & web

I built the API and instructor console for a [VR learning platform](https://sergeychaliy2.github.io/projects.html?lang=en&cat=web&q=Learning+Platform). Instructors pick a scenario, configure its stages and launch it on a headset. Roles determine who can start a session. WebSockets carry live updates back to the console.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/session.svg#still">
  <img src="./assets/session.svg" width="100%" alt="A simplified view of the instructor console, backend and VR headset exchanging session data.">
</picture>

- **APIs and payments.** For a [store connected to a mobile game](https://sergeychaliy2.github.io/projects.html?lang=en&q=E-commerce+Platform), I built the REST API, connected YooKassa and validated payment notifications on the server.
- **Data and infrastructure.** I design schemas, write migrations and tune queries in **PostgreSQL and MongoDB**. I deployed services in Yandex Cloud with Docker, CI/CD and monitoring. I also run on-premises services for private networks.
- **Web clients.** I build dashboards and storefronts with **React and Next.js**, backed by REST APIs in **Node.js and Express**. My [NEXA demo](https://sergeychaliy2.github.io/projects.html?lang=en&q=NEXA+ERP) shows how to navigate a 3D plant map, open workshop reports and ask an AI assistant about sample data.

[Web & backend](https://sergeychaliy2.github.io/projects.html?lang=en&cat=web) · [Tools & embedded](https://sergeychaliy2.github.io/projects.html?lang=en&cat=tools)

## <img src="./assets/playables.svg" width="28" height="28" align="absmiddle" alt=""> AI Game Builder

**[Five-drop playable](https://sergeychaliy2.github.io/fruit-merge/?playable)** · [Full game](https://sergeychaliy2.github.io/fruit-merge/) · [Code](https://github.com/sergeychaliy2/sergeychaliy2.github.io/tree/main/fruit-merge)

<p align="center">
  <a href="https://sergeychaliy2.github.io/fruit-merge/?playable"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/fruit-still.webp">
    <img src="./assets/fruit-loop.webp" width="62.4%" alt="Fruit Merge gameplay. Drop two matching fruits to merge them.">
  </picture></a>
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Neon+Dash"><img src="./assets/neon-dash.webp" width="35.1%" alt="Neon Dash mobile design"></a>
</p>

I used AI for the art and code in **Fruit Merge**, then tuned collisions, touch input and animation. The full game and the HTML5 playable share a fixed physics step of 1/120 of a second. You can try five drops without changing your saved round.

I also built a **Unity Editor tool for playable ads**. It packs assets into a single HTML file, recompresses textures and checks the result against ad network size limits. In [Neon Dash](https://github.com/sergeychaliy2/Neon-Dash), I separated game rules and simulation in Dart from rendering, effects and input in Flutter.

[Watch gameplay](https://sergeychaliy2.github.io/fruit-merge/gameplay.mp4) · [Playables](https://sergeychaliy2.github.io/projects.html?lang=en&cat=playables) · [AI gallery](https://sergeychaliy2.github.io/projects.html?lang=en&cat=builder)

## <img src="./assets/mobile.svg" width="28" height="28" align="absmiddle" alt=""> Mobile & voice AI

<p align="center">
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Virtual+instructor"><img src="./assets/instructor.webp" width="48%" alt="AI training guide"></a>
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;q=Timber+Measurement"><img src="./assets/timber.webp" width="48%" alt="Timber measurement from a photo"></a>
</p>

- **Mobile apps.** [My NovSU](https://sergeychaliy2.github.io/projects.html?lang=en&q=My+NovSU) brings timetables, grades and campus navigation to iOS and Android. I also worked on a [GPS tracker](https://sergeychaliy2.github.io/projects.html?lang=en&q=GPS+Tracker) and a [timber measurement app](https://sergeychaliy2.github.io/projects.html?lang=en&q=Timber+Measurement) that counts logs from photos.
- **Voice assistants.** My [Flutter client](https://github.com/sergeychaliy2/assistant_webstreaming) streams an avatar over LiveKit and WebRTC. The [Unity version](https://github.com/sergeychaliy2/assistant_webstreaming_unity) synchronizes speech with facial animation.
- **On-premises AI.** For industrial simulators I connected local language models to speech recognition and synthesis through n8n. Operators can ask for guidance while working inside a closed network.

## <img src="./assets/career-icon.svg" width="28" height="28" align="absmiddle" alt=""> Experience & tools

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/platforms.svg#still">
  <img src="./assets/platforms.svg" width="100%" alt="Games, XR, mobile apps and web development">
</picture>

<details>
<summary><strong>Selected work by discipline</strong></summary>

- **Unity and XR.** I lead industrial XR projects from requirements to acceptance testing. For an XR studio, I delivered training simulators and mixed reality installations for UAE clients, migrated assets to Addressables and automated nightly builds.
- **Mobile games.** I worked on metagame mechanics, timed events, UI and animation, and optimized memory use and loading on mobile. On other mobile projects I implemented subscriptions, server-side purchase validation and feature flags, and set up automated builds and tests.
- **Browser games.** I develop HTML5 games and multiplayer modes for phones, computers and TVs. I adapt controls to each device and profile performance and download size.
- **Backend and commerce.** I connected Flutter and Unity clients to a store, handled payment notifications and managed database migrations and production monitoring.
- **Applied machine learning.** At a university engineering school I collected and labeled motion capture data, trained models in Python and integrated them into Unity to give feedback during rehabilitation exercises.

</details>

<img src="./assets/toolkit.svg" width="100%" alt="Unity, C#, Node.js, TypeScript, React, Flutter, Python and Docker">

<details>
<summary><strong>Languages and tools</strong></summary>

- **Games and XR** — C#, Unity, OpenXR, MRTK, SteamVR, Photon Fusion, Mirror, Addressables. I’ve shipped builds for Quest, HoloLens, Vive, XREAL and PC.
- **Profiling** — Unity Profiler, Memory Profiler, Frame Debugger and RenderDoc.
- **Backend and web** — JavaScript, TypeScript, Node.js, Express, React, Next.js, PostgreSQL, MongoDB, Firebase, REST and WebSockets.
- **Mobile and embedded** — Dart, Flutter, native Android and iOS modules, C and C++ for [automotive navigation](https://sergeychaliy2.github.io/projects.html?lang=en&q=Automotive+Firmware).
- **AI and automation** — Python, motion capture, speech recognition and synthesis, local language models, n8n, Docker and GitHub Actions.

</details>

<p align="center">
  <a href="https://github.com/sergeychaliy2?tab=repositories"><strong>Public repositories</strong></a> ·
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;cat=unity">Unity &amp; XR</a> ·
  <a href="https://sergeychaliy2.github.io/projects.html?lang=en&amp;cat=mobile">Apps</a>
</p>

<a href="https://github.com/sergeychaliy2?tab=repositories">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/branches.svg#still">
    <img src="./assets/branches.svg" width="100%" alt="Browse my public repositories">
  </picture>
</a>

<a href="https://sergeychaliy2.github.io/?lang=en">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/finish-line.svg#still">
  <img src="./assets/finish-line.svg" width="100%" alt="Explore my work. Open my portfolio.">
</picture>
</a>

<p align="center">
  <a href="https://t.me/russianew_s">Telegram</a> ·
  <a href="https://www.linkedin.com/in/sergey-chaliy-b77510327/">LinkedIn</a> ·
  <a href="mailto:sergeyviarovich@gmail.com">Email</a>
</p>
