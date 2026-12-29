# LiveWallpaper Lite

**Native live wallpapers for macOS — free, ad-free, no subscriptions.**

![Platform](https://img.shields.io/badge/platform-macOS%2013%2B-black)
![Architecture](https://img.shields.io/badge/arch-Apple%20Silicon%20%7C%20Intel-blue)
![Version](https://img.shields.io/badge/version-1.0.58-brightgreen)
![Price](https://img.shields.io/badge/price-free-success)
![Ads](https://img.shields.io/badge/ads-none-lightgrey)

LiveWallpaper Lite is a lightweight native macOS app that turns 4K video files into smooth desktop wallpapers, adds elegant clock / weather / currency widgets, and pauses itself intelligently to save battery. No account, no ads, no telemetry, no feature locks.

<!-- README_SCREENSHOTS_START -->
<p align="center">
  <img src="https://github.com/nbaiiika23/LiveWallpaper-Lite/releases/download/readme-assets/screenshot_1.jpg" alt="LiveWallpaper Lite — 4K wallpaper gallery" width="49%">
  <img src="https://github.com/nbaiiika23/LiveWallpaper-Lite/releases/download/readme-assets/screenshot_2.jpg" alt="LiveWallpaper Lite — playback and energy-saving settings" width="49%">
</p>
<!-- README_SCREENSHOTS_END -->

**Download:** [LiveWallpaper-Lite.dmg — permanent GitHub link](https://github.com/nbaiiika23/LiveWallpaper-Lite/releases/latest/download/LiveWallpaper-Lite.dmg) · [Yandex Disk](https://yandex.ru/d/z05KZH2YAGP1Ag)

---

## Languages / Языки

The app interface is available in **10 languages**; this README page is translated into **20 languages**.
Интерфейс приложения поддерживает **10 языков**, а эта страница описания переведена на **20 языков**.

[English](#english) · [Русский](#русский) · [Deutsch](#deutsch) · [Français](#français) · [Español](#español) · [Italiano](#italiano) · [Português](#português) · [中文](#中文) · [日本語](#日本語) · [한국어](#한국어) · [العربية](#العربية) · [हिन्दी](#हिन्दी) · [Türkçe](#türkçe) · [Polski](#polski) · [Українська](#українська) · [Nederlands](#nederlands) · [Svenska](#svenska) · [Tiếng Việt](#tiếng-việt) · [ไทย](#ไทย) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### About

LiveWallpaper Lite is a free, native live-wallpaper engine for macOS 13 Ventura or newer, running natively on both Apple Silicon and Intel Macs. It renders video wallpapers with AVFoundation and hardware decoding, so your desktop stays smooth while CPU load and battery drain stay low. Version **1.0.58** is the current release (previous: 1.0.24). Everything is included: 4K video wallpapers, multi-monitor support, panorama, widgets, screensaver mode and smart auto-pause — with no ads, no subscriptions and no artificial limits.

### Key features

- **4K video wallpapers** — import any MP4/MOV clip; the app optimizes it for smooth playback and keeps a static fallback frame.
- **Multi-monitor & panorama** — a separate wallpaper for every display, or one wide video spanning all screens; per-display scaling and cropping.
- **Desktop widgets** — analog/digital clock with styles and scaling, weather (current conditions, hourly forecast, geolocation), currency rates (USD, EUR, CNY, RUB and more) and crypto (BTC, ETH, custom tickers).
- **Full-screen screensaver** — the same live scene as a system screensaver with a dedicated exit gesture.
- **Smart auto-pause** — pauses on battery, in fullscreen apps, on lock/sleep, during Spaces switching, and after wake-up, with a short protection window for smooth animations.
- **Low CPU & battery usage** — paused rendering when hidden, 30 Hz throttling, Core Animation-driven ticker, frame freezing, no polling loops.
- **Library & playlists** — drag-and-drop import, starter collection, shuffle, per-wallpaper settings, static frame on exit.
- **Privacy first** — no accounts, no ads, no analytics. The network is used for optional weather and currency rates, plus periodic checks for app updates and new wallpapers in the public Yandex Disk catalog.

### System requirements

| | |
|---|---|
| OS | macOS 13 Ventura or newer (deployment target 13.5) |
| CPU | Apple Silicon (arm64) or Intel (x86_64) |
| RAM | 4 GB minimum, 8 GB recommended for 4K |
| Disk | ~150 MB plus your video library |

### Download & first launch

1. Download the current installer: **[LiveWallpaper-Lite.dmg](https://github.com/nbaiiika23/LiveWallpaper-Lite/releases/latest/download/LiveWallpaper-Lite.dmg)** — this permanent link always points to the latest build. A mirror is available on [Yandex Disk](https://yandex.ru/d/z05KZH2YAGP1Ag).
2. Open the DMG and run **`FastInstall.command`** — it copies the app to `/Applications`, clears the quarantine flag and launches it.
3. Or drag **LiveWallpaper Lite.app** into *Applications* and open it manually.
4. If macOS blocks the app (the build is ad-hoc signed, not notarized), open **System Settings → Privacy & Security** and click **Open Anyway**, then confirm with Touch ID or your password.

### FAQ

**Is it really free?** Yes — all features, no ads, no subscriptions, no paid tiers.

**Does it drain the battery?** The engine pauses rendering when the desktop is not visible and throttles to 30 Hz; measured load is typically a few percent CPU.

**Does it work with multiple displays?** Yes, including mixed Retina/non-Retina setups and panorama spanning.

**Where are settings stored?** In `UserDefaults` and `~/Library/Application Support/LiveWallpaper Lite`.

### Support the project

LiveWallpaper Lite is completely free — no ads, no subscriptions, no paid tiers. Development is independent, and new releases are funded by voluntary donations. If you would like to support the project and the release of updates, you can:

- make a voluntary donation via **[Lava.top](https://app.lava.top/2956676438?tabId=donate)**;
- or write to the author at **[nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)**.

Thank you for using LiveWallpaper Lite!

### Contact

Author: **NBAIIIKA** — [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### About the project and support

LiveWallpaper Lite is a free personal project by a single author, created and developed in spare time outside their main job. Personal technical support is not provided, and new features and fixes are released as time and energy allow. You can discuss the app and share ideas in the Discussions tab.
<!-- README_SUPPORT_END -->

---

## Русский

### О проекте

LiveWallpaper Lite — бесплатные нативные живые обои для macOS 13 Ventura и новее, с поддержкой Apple Silicon и Intel. Видео воспроизводится через AVFoundation с аппаратным декодированием, поэтому рабочий стол остаётся плавным, а нагрузка на процессор и батарею — минимальной. Актуальная версия — **1.0.58** (предыдущая — 1.0.24). Всё включено: 4K-видеообои, мультимониторность, панорама, виджеты, полноэкранная заставка и умная автопауза — без рекламы, подписок и ограничений.

### Ключевые функции

- **4K видео-обои** — импорт любых MP4/MOV, автоматическая оптимизация под плавное воспроизведение и статичный кадр-заглушка.
- **Мультимониторность и панорама** — отдельные обои для каждого дисплея или одно широкое видео на все экраны, с независимым масштабом и кадрированием.
- **Виджеты на рабочем столе** — часы (аналоговые и цифровые, стили, масштаб), погода (текущие условия, почасовой прогноз, геолокация), курсы валют (USD, EUR, CNY, RUB и другие) и криптовалют (BTC, ETH, свои тикеры).
- **Полноэкранная заставка** — та же живая сцена в режиме системной заставки с отдельным жестом выхода.
- **Умная автопауза** — пауза при работе от батареи, в полноэкранных приложениях, при блокировке/сне, при переключении Spaces и после пробуждения, с коротким защитным окном для плавной анимации.
- **Низкое потребление CPU и батареи** — остановка рендера в фоне, троттлинг 30 Гц, анимация бегущей строки на Core Animation, заморозка кадра, отсутствие циклов опроса.
- **Библиотека и плейлисты** — drag-and-drop импорт, стартовая коллекция, перемешивание, настройки для каждого ролика, статичный кадр при выходе.
- **Приватность** — без аккаунтов, рекламы и аналитики; сеть используется для погоды и курсов валют (по вашему выбору), а также периодической проверки обновлений приложения и новых обоев в публичном каталоге на Яндекс.Диске.

### Системные требования

| | |
|---|---|
| ОС | macOS 13 Ventura или новее (цель сборки 13.5) |
| Процессор | Apple Silicon (arm64) или Intel (x86_64) |
| Память | от 4 ГБ, рекомендуется 8 ГБ для 4K |
| Диск | ~150 МБ плюс ваша коллекция видео |

### Скачивание и первый запуск

1. Скачайте актуальный установщик: **[LiveWallpaper-Lite.dmg](https://github.com/nbaiiika23/LiveWallpaper-Lite/releases/latest/download/LiveWallpaper-Lite.dmg)** — постоянная ссылка всегда ведёт на свежую сборку. Зеркало — на [Яндекс.Диске](https://yandex.ru/d/z05KZH2YAGP1Ag).
2. Откройте DMG и запустите **`FastInstall.command`** — он скопирует приложение в `/Applications`, снимет карантин и запустит его.
3. Либо перетащите **LiveWallpaper Lite.app** в *Программы* и откройте вручную.
4. Если macOS блокирует запуск (сборка подписана ad-hoc, без нотаризации), откройте **Системные настройки → Конфиденциальность и безопасность** и нажмите **Всё равно открыть**, подтвердив Touch ID или паролем.

### Частые вопросы

**Это действительно бесплатно?** Да — все функции доступны без рекламы, подписок и платных тарифов.

**Сажает ли приложение батарею?** Рендер останавливается, когда рабочий стол не виден, частота ограничена 30 Гц; типичная нагрузка — несколько процентов CPU.

**Работает ли с несколькими мониторами?** Да, включая смешанные Retina/не-Retina конфигурации и панораму на все экраны.

**Где хранятся настройки?** В `UserDefaults` и `~/Library/Application Support/LiveWallpaper Lite`.

### Поддержать разработку

LiveWallpaper Lite полностью бесплатен — без рекламы, подписок и платных тарифов. Разработка независимая, а выход обновлений поддерживается добровольными донатами. Если вы хотите поддержать проект и новые версии, вы можете:

- сделать добровольный донат через **[Lava.top](https://app.lava.top/2956676438?tabId=donate)**;
- или написать автору на **[nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)**.

Спасибо, что пользуетесь LiveWallpaper Lite!

### Контакты

Автор: **NBAIIIKA** — [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### О проекте и поддержке

LiveWallpaper Lite — бесплатный личный проект одного автора, который создаётся и развивается в свободное от основной работы время. Персональная техподдержка не оказывается, а новые функции и исправления выходят по мере наличия времени и сил. Обсудить программу и поделиться идеями можно во вкладке Discussions.
<!-- README_SUPPORT_END -->

---

## Deutsch

**Kostenlose native Live-Wallpaper für macOS 13+ (Apple Silicon & Intel) — ohne Werbung, Abos oder Limits.**

- **4K-Video-Wallpaper** mit AVFoundation und Hardware-Decoding, flüssig und akkuschonend.
- **Multi-Monitor & Panorama** — eigenes Video pro Bildschirm oder ein breites Panorama über alle Displays.
- **Widgets** — Uhr (analog/digital), Wetter mit Stundenprognose, Währungs- und Krypto-Kurse (USD, EUR, CNY, BTC, ETH).
- **Vollbild-Bildschirmschoner** und **intelligente Auto-Pause** (Akku, Vollbild-Apps, Sperre, Spaces-Wechsel).
- **Geringe CPU-/Akku-Last** durch pausiertes Rendering, 30-Hz-Drosselung und Core-Animation-Ticker.

**Download:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Erster Start:** DMG öffnen → `FastInstall.command` ausführen, oder App nach *Programme* ziehen und starten; bei Gatekeeper-Warnung *Systemeinstellungen → Datenschutz & Sicherheit → Trotzdem öffnen*.

**Unterstützen:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Über das Projekt und die Unterstützung

LiveWallpaper Lite ist ein kostenloses persönliches Projekt eines einzelnen Autors, das in seiner Freizeit neben dem Hauptberuf entsteht und weiterentwickelt wird. Persönlicher technischer Support wird nicht angeboten, und neue Funktionen und Fehlerbehebungen erscheinen, sobald dafür Zeit und Kraft vorhanden sind. Über die App diskutieren und Ideen teilen können Sie im Tab Discussions.
<!-- README_SUPPORT_END -->

---

## Français

**Fonds d'écran animés natifs et gratuits pour macOS 13+ (Apple Silicon et Intel) — sans publicité, abonnement ni limitation.**

- **Fonds d'écran vidéo 4K** décodés par AVFoundation, fluides et économes en batterie.
- **Multi-écrans et panorama** — une vidéo par écran ou un panorama couvrant tous les moniteurs.
- **Widgets** — horloge analogique/numérique, météo avec prévisions horaires, taux de change et cryptomonnaies (USD, EUR, CNY, BTC, ETH).
- **Économiseur d'écran plein écran** et **pause intelligente** (batterie, apps plein écran, verrouillage, changement d'espace).
- **Faible consommation CPU/batterie** : rendu en pause, limitation à 30 Hz, ticker Core Animation.

**Téléchargement :** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Premier lancement :** ouvrez le DMG → `FastInstall.command`, ou glissez l'app dans *Applications* ; en cas de blocage Gatekeeper : *Réglages Système → Confidentialité et sécurité → Ouvrir quand même*.

**Soutenir:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### À propos du projet et de l'assistance

LiveWallpaper Lite est un projet personnel gratuit d'un seul auteur, créé et développé pendant son temps libre, en dehors de son travail principal. Aucune assistance technique personnelle n'est fournie, et les nouvelles fonctionnalités et corrections sont publiées selon le temps et l'énergie disponibles. Vous pouvez discuter de l'application et partager vos idées dans l'onglet Discussions.
<!-- README_SUPPORT_END -->

---

## Español

**Fondos de pantalla animados nativos y gratuitos para macOS 13+ (Apple Silicon e Intel), sin anuncios, suscripciones ni límites.**

- **Fondos de vídeo 4K** con AVFoundation y decodificación por hardware.
- **Multimonitor y panorama** — un vídeo por pantalla o un panorama para todos los monitores.
- **Widgets** — reloj analógico/digital, clima con previsión por horas, tipos de cambio y criptomonedas (USD, EUR, CNY, BTC, ETH).
- **Salvapantallas a pantalla completa** y **pausa inteligente** (batería, apps a pantalla completa, bloqueo, cambio de Spaces).
- **Bajo consumo de CPU y batería** gracias al renderizado en pausa y la limitación a 30 Hz.

**Descarga:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Primer inicio:** abre el DMG → `FastInstall.command`, o arrastra la app a *Aplicaciones*; si Gatekeeper la bloquea: *Ajustes del Sistema → Privacidad y seguridad → Abrir de todos modos*.

**Apoyar:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Sobre el proyecto y el soporte

LiveWallpaper Lite es un proyecto personal gratuito de un único autor, creado y desarrollado en su tiempo libre, fuera de su trabajo principal. No se ofrece soporte técnico personal, y las nuevas funciones y correcciones se publican según la disponibilidad de tiempo y energía. Puedes comentar la aplicación y compartir ideas en la pestaña Discussions.
<!-- README_SUPPORT_END -->

---

## Italiano

**Sfondi animati nativi e gratuiti per macOS 13+ (Apple Silicon e Intel), senza pubblicità, abbonamenti o limiti.**

- **Sfondi video 4K** con AVFoundation e decodifica hardware.
- **Multi-monitor e panorama** — un video per schermo o un panorama su tutti i display.
- **Widget** — orologio analogico/digitale, meteo con previsioni orarie, tassi di cambio e criptovalute (USD, EUR, CNY, BTC, ETH).
- **Salvaschermo a tutto schermo** e **pausa intelligente** (batteria, app a tutto schermo, blocco, cambio di Space).
- **Consumo ridotto di CPU e batteria** con rendering sospeso e limite a 30 Hz.

**Download:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Primo avvio:** apri il DMG → `FastInstall.command`, oppure trascina l'app in *Applicazioni*; se Gatekeeper blocca: *Impostazioni di Sistema → Privacy e sicurezza → Apri comunque*.

**Sostieni:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Informazioni sul progetto e sul supporto

LiveWallpaper Lite è un progetto personale gratuito di un solo autore, creato e sviluppato nel tempo libero, fuori dal lavoro principale. Il supporto tecnico personale non viene fornito, e nuove funzioni e correzioni vengono rilasciate in base al tempo e alle energie disponibili. Puoi parlare dell'app e condividere idee nella scheda Discussions.
<!-- README_SUPPORT_END -->

---

## Português

**Papéis de parede animados nativos e gratuitos para macOS 13+ (Apple Silicon e Intel), sem anúncios, assinaturas ou limites.**

- **Papéis de parede em vídeo 4K** com AVFoundation e decodificação por hardware.
- **Vários monitores e panorama** — um vídeo por tela ou um panorama para todos os monitores.
- **Widgets** — relógio analógico/digital, clima com previsão horária, câmbio e criptomoedas (USD, EUR, CNY, BTC, ETH).
- **Protetor de tela em tela cheia** e **pausa inteligente** (bateria, apps em tela cheia, bloqueio, troca de Spaces).
- **Baixo consumo de CPU e bateria** com renderização pausada e limitação a 30 Hz.

**Download:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Primeira execução:** abra o DMG → `FastInstall.command`, ou arraste o app para *Aplicativos*; se o Gatekeeper bloquear: *Ajustes do Sistema → Privacidade e Segurança → Abrir de qualquer forma*.

**Apoiar:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Sobre o projeto e o suporte

LiveWallpaper Lite é um projeto pessoal gratuito de um único autor, criado e desenvolvido no tempo livre, fora do trabalho principal. Não há suporte técnico pessoal, e novos recursos e correções são lançados conforme a disponibilidade de tempo e energia. Você pode discutir o aplicativo e compartilhar ideias na aba Discussions.
<!-- README_SUPPORT_END -->

---

## 中文

**免费的原生 macOS 动态壁纸（macOS 13+，支持 Apple Silicon 与 Intel），无广告、无订阅、无功能限制。**

- **4K 视频壁纸**，基于 AVFoundation 硬件解码，播放流畅。
- **多显示器与全景** —— 每个屏幕独立视频，或一段全景视频横跨所有屏幕。
- **桌面小组件** —— 时钟（模拟/数字）、天气与逐小时预报、汇率与加密货币（USD、EUR、CNY、BTC、ETH）。
- **全屏屏保模式** 与 **智能自动暂停**（电池供电、全屏应用、锁屏、切换空间时暂停）。
- **低 CPU 与电池占用**：隐藏时停止渲染、30 Hz 节流、Core Animation 驱动。

**下载：** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **首次启动：** 打开 DMG 并运行 `FastInstall.command`，或将应用拖入*应用程序*文件夹；若被 Gatekeeper 拦截，请前往*系统设置 → 隐私与安全性 → 仍要打开*。

**支持项目:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### 关于项目与支持

LiveWallpaper Lite 是单一作者的个人免费项目，在主要工作之外的空闲时间里制作和更新。不提供个人技术支持，新功能和修复会根据时间和精力情况发布。欢迎在 Discussions 标签页中讨论程序并分享想法。
<!-- README_SUPPORT_END -->

---

## 日本語

**macOS 13+（Apple Silicon / Intel）向けの無料ネイティブ動く壁紙。広告・サブスク・機能制限はありません。**

- **4K 動画壁紙**（AVFoundation とハードウェアデコードで滑らかに再生）。
- **マルチディスプレイ＆パノラマ** — 画面ごとに別動画、または全画面にまたがるパノラマ。
- **ウィジェット** — アナログ/デジタル時計、天気と時間別予報、為替レート、暗号資産（USD、EUR、CNY、BTC、ETH）。
- **フルスクリーン・スクリーンセーバー** と **スマート自動一時停止**（バッテリー、全画面アプリ、ロック、Spaces 切り替え時）。
- **低い CPU / バッテリー消費**：非表示時の描画停止、30 Hz 制限、Core Animation ティッカー。

**ダウンロード：** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **初回起動：** DMG を開いて `FastInstall.command` を実行、またはアプリを*アプリケーション*へドラッグ。Gatekeeper にブロックされた場合は*システム設定 → プライバシーとセキュリティ → このまま開く*。

**支援:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### プロジェクトとサポートについて

LiveWallpaper Lite は、作者一人が本業の合間に自由時間を使って制作・開発している無料の個人プロジェクトです。個人向けの技術サポートは提供されておらず、新機能や修正は時間と余力のあるときに公開されます。アプリについての議論やアイデアの共有は Discussions タブからどうぞ。
<!-- README_SUPPORT_END -->

---

## 한국어

**macOS 13+ (Apple Silicon 및 Intel)용 무료 네이티브 라이브 배경화면. 광고·구독·기능 제한이 없습니다.**

- **4K 동영상 배경화면** — AVFoundation 하드웨어 디코딩으로 부드럽게 재생.
- **멀티 모니터 및 파노라마** — 디스플레이마다 개별 영상 또는 모든 화면을 잇는 파노라마.
- **위젯** — 아날로그/디지털 시계, 시간별 날씨 예보, 환율, 암호화폐(USD, EUR, CNY, BTC, ETH).
- **전체 화면 화면 보호기** 및 **스마트 자동 일시정지**(배터리, 전체 화면 앱, 잠금, Spaces 전환 시).
- **낮은 CPU·배터리 사용량** — 숨김 시 렌더링 중지, 30 Hz 제한, Core Animation 티커.

**다운로드:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **첫 실행:** DMG를 열고 `FastInstall.command` 실행, 또는 앱을 *응용 프로그램*으로 드래그. Gatekeeper가 차단하면 *시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기*.

**후원:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### 프로젝트 및 지원 안내

LiveWallpaper Lite는 한 명의 제작자가 본업 외의 여가 시간에 만들고 발전시키는 무료 개인 프로젝트입니다. 개인 기술 지원은 제공되지 않으며, 새 기능과 수정 사항은 시간과 여력이 되는 대로 배포됩니다. 앱에 대해 논의하고 아이디어를 나누는 것은 Discussions 탭에서 하실 수 있습니다.
<!-- README_SUPPORT_END -->

---

## العربية

**خلفيات متحركة أصلية ومجانية لنظام macOS 13+ (Apple Silicon وIntel)، بلا إعلانات أو اشتراكات أو قيود.**

- **خلفيات فيديو بدقة 4K** مع فك ترميز عتادي عبر AVFoundation.
- **شاشات متعددة وبانوراما** — فيديو مستقل لكل شاشة أو بانوراما تمتد على جميع الشاشات.
- **أدوات سطح المكتب** — ساعة رقمية/تناظرية، طقس مع توقعات بالساعة، أسعار العملات والعملات الرقمية (USD، EUR، CNY، BTC، ETH).
- **شاشة توقف ملء الشاشة** و**إيقاف تلقائي ذكي** (البطارية، التطبيقات بملء الشاشة، القفل، تبديل Spaces).
- **استهلاك منخفض للمعالج والبطارية** عبر إيقاف العرض عند الإخفاء وتحديد 30 هرتز.

**التحميل:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **أول تشغيل:** افتح ملف DMG وشغّل `FastInstall.command`، أو اسحب التطبيق إلى *التطبيقات*؛ إذا منعه Gatekeeper فاذهب إلى *إعدادات النظام → الخصوصية والأمان → فتح على أي حال*.

**دعم المشروع:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### حول المشروع والدعم

LiveWallpaper Lite مشروع شخصي مجاني لمؤلف واحد، يُنشأ ويتطور في وقت الفراغ خارج العمل الأساسي. لا يُقدَّم دعم فني شخصي، وتصدر الميزات الجديدة والإصلاحات حسب توفر الوقت والطاقة. يمكنك مناقشة التطبيق ومشاركة أفكارك في علامة التبويب Discussions.
<!-- README_SUPPORT_END -->

---

## हिन्दी

**macOS 13+ (Apple Silicon और Intel) के लिए मुफ़्त नेटिव लाइव वॉलपेपर — बिना विज्ञापन, सब्सक्रिप्शन या सीमाओं के।**

- **4K वीडियो वॉलपेपर** — AVFoundation हार्डवेयर डिकोडिंग के साथ सहज प्लेबैक।
- **मल्टी-मॉनिटर और पैनोरमा** — हर डिस्प्ले के लिए अलग वीडियो या सभी स्क्रीन पर फैला पैनोरमा।
- **विजेट** — घड़ी (एनालॉग/डिजिटल), मौसम और प्रति-घंटे पूर्वानुमान, मुद्रा दरें, क्रिप्टो (USD, EUR, CNY, BTC, ETH)।
- **फुल-स्क्रीन स्क्रीनसेवर** और **स्मार्ट ऑटो-पॉज़** (बैटरी, फुल-स्क्रीन ऐप, लॉक, Spaces बदलने पर)।
- **कम CPU और बैटरी खपत** — छिपे होने पर रेंडरिंग रुकती है, 30 Hz थ्रॉटलिंग।

**डाउनलोड:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **पहला लॉन्च:** DMG खोलें और `FastInstall.command` चलाएँ, या ऐप को *Applications* में खींचें; Gatekeeper रोके तो *System Settings → Privacy & Security → Open Anyway*।

**समर्थन करें:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### परियोजना और सहायता के बारे में

LiveWallpaper Lite एक ही लेखक की मुफ़्त व्यक्तिगत परियोजना है, जिसे मुख्य काम के अलावा खाली समय में बनाया और विकसित किया जाता है। व्यक्तिगत तकनीकी सहायता नहीं दी जाती, और नई सुविधाएँ व सुधार समय और ऊर्जा उपलब्ध होने पर जारी किए जाते हैं। ऐप पर चर्चा करने और विचार साझा करने के लिए Discussions टैब उपलब्ध है।
<!-- README_SUPPORT_END -->

---

## Türkçe

**macOS 13+ (Apple Silicon ve Intel) için ücretsiz yerel canlı duvar kağıtları — reklamsız, aboneliksiz ve sınırsız.**

- **4K video duvar kağıtları** — AVFoundation donanım kod çözme ile akıcı oynatma.
- **Çoklu monitör ve panorama** — her ekran için ayrı video veya tüm ekranlara yayılan panorama.
- **Araçlar** — analog/dijital saat, saatlik hava tahmini, döviz kurları ve kripto (USD, EUR, CNY, BTC, ETH).
- **Tam ekran ekran koruyucu** ve **akıllı otomatik duraklatma** (pil, tam ekran uygulamalar, kilit, Spaces geçişi).
- **Düşük CPU ve pil tüketimi** — gizliyken render durur, 30 Hz sınırı.

**İndir:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **İlk çalıştırma:** DMG'yi açıp `FastInstall.command` çalıştırın veya uygulamayı *Applications* klasörüne sürükleyin; Gatekeeper engellerse *Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç*.

**Destekle:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Proje ve destek hakkında

LiveWallpaper Lite, tek bir yazarın asıl işinin dışında boş zamanlarında oluşturup geliştirdiği ücretsiz kişisel bir projedir. Kişisel teknik destek verilmez; yeni özellikler ve düzeltmeler zaman ve enerji oldukça yayımlanır. Uygulamayı tartışmak ve fikir paylaşmak için Discussions sekmesini kullanabilirsiniz.
<!-- README_SUPPORT_END -->

---

## Polski

**Darmowe natywne tapety na żywo dla macOS 13+ (Apple Silicon i Intel) — bez reklam, subskrypcji i ograniczeń.**

- **Tapety wideo 4K** z dekodowaniem sprzętowym AVFoundation.
- **Wiele monitorów i panorama** — osobny film dla każdego ekranu lub panorama na wszystkie ekrany.
- **Widgety** — zegar analogowy/cyfrowy, pogoda z prognozą godzinną, kursy walut i kryptowalut (USD, EUR, CNY, BTC, ETH).
- **Wygaszacz pełnoekranowy** i **inteligentna autopauza** (bateria, aplikacje pełnoekranowe, blokada, przełączanie Spaces).
- **Niskie zużycie CPU i baterii** — wstrzymywanie renderowania i limit 30 Hz.

**Pobierz:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Pierwsze uruchomienie:** otwórz DMG i uruchom `FastInstall.command` lub przeciągnij aplikację do *Programy*; jeśli Gatekeeper zablokuje: *Ustawienia systemowe → Prywatność i bezpieczeństwo → Otwórz mimo to*.

**Wesprzyj:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### O projekcie i wsparciu

LiveWallpaper Lite to darmowy osobisty projekt jednego autora, tworzony i rozwijany w czasie wolnym od pracy zarobkowej. Wsparcie techniczne dla użytkowników nie jest zapewniane, a nowe funkcje i poprawki pojawiają się w miarę dostępności czasu i sił. O programie można porozmawiać i podzielić się pomysłami w zakładce Discussions.
<!-- README_SUPPORT_END -->

---

## Українська

**Безкоштовні нативні живі шпалери для macOS 13+ (Apple Silicon та Intel) — без реклами, підписок і обмежень.**

- **4K відеошпалери** з апаратним декодуванням AVFoundation.
- **Мультимоніторність і панорама** — окреме відео для кожного дисплея або панорама на всі екрани.
- **Віджети** — годинник (аналоговий/цифровий), погода з погодинним прогнозом, курси валют і криптовалют (USD, EUR, CNY, BTC, ETH).
- **Повноекранна заставка** і **розумна автопауза** (батарея, повноекранні програми, блокування, перемикання Spaces).
- **Низьке споживання CPU та батареї** — зупинка рендерингу у фоні, обмеження 30 Гц.

**Завантаження:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Перший запуск:** відкрийте DMG і запустіть `FastInstall.command` або перетягніть програму в *Програми*; якщо Gatekeeper блокує: *Системні налаштування → Конфіденційність і безпека → Все одно відкрити*.

**Підтримати:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Про проєкт і підтримку

LiveWallpaper Lite — безкоштовний особистий проєкт одного автора, який створюється й розвивається у вільний від основної роботи час. Персональна технічна підтримка не надається, а нові функції та виправлення виходять у міру наявності часу й сил. Обговорити програму та поділитися ідеями можна у вкладці Discussions.
<!-- README_SUPPORT_END -->

---

## Nederlands

**Gratis native live-wallpapers voor macOS 13+ (Apple Silicon en Intel) — zonder advertenties, abonnementen of beperkingen.**

- **4K-videowallpapers** met hardware-decoding via AVFoundation.
- **Meerdere monitoren en panorama** — een eigen video per scherm of één panorama over alle displays.
- **Widgets** — analoge/digitale klok, weer met uurvoorspelling, valutakoersen en crypto (USD, EUR, CNY, BTC, ETH).
- **Volledig scherm screensaver** en **slimme automatische pauze** (accu, volledig scherm-apps, vergrendeling, Spaces wisselen).
- **Laag CPU- en accuverbruik** — rendering stopt wanneer verborgen, 30 Hz-limiet.

**Download:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Eerste start:** open de DMG en voer `FastInstall.command` uit, of sleep de app naar *Programma's*; blokkeert Gatekeeper: *Systeeminstellingen → Privacy en beveiliging → Toch openen*.

**Steunen:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Over het project en support

LiveWallpaper Lite is een gratis persoonlijk project van één auteur, dat in vrije tijd naast het hoofdwerk wordt gemaakt en ontwikkeld. Er wordt geen persoonlijke technische ondersteuning geboden, en nieuwe functies en oplossingen verschijnen zodra daar tijd en energie voor is. Je kunt de app bespreken en ideeën delen in het tabblad Discussions.
<!-- README_SUPPORT_END -->

---

## Svenska

**Gratis inbyggda levande skrivbordsbakgrunder för macOS 13+ (Apple Silicon och Intel) — utan reklam, prenumerationer eller begränsningar.**

- **4K-videobakgrunder** med hårdvarudekodning via AVFoundation.
- **Flera skärmar och panorama** — en egen video per skärm eller en panorama över alla skärmar.
- **Widgets** — analog/digital klocka, väder med timprognos, valutakurser och krypto (USD, EUR, CNY, BTC, ETH).
- **Helskärmsskärmsläckare** och **smart autopaus** (batteri, helskärmsappar, lås, byte av Spaces).
- **Låg CPU- och batteriförbrukning** — rendering pausas när den är dold, 30 Hz-gräns.

**Ladda ner:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Första starten:** öppna DMG-filen och kör `FastInstall.command`, eller dra appen till *Program*; om Gatekeeper blockerar: *Systeminställningar → Integritet och säkerhet → Öppna ändå*.

**Stöd:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Om projektet och support

LiveWallpaper Lite är ett gratis personligt projekt av en enda författare, som skapas och utvecklas på fritiden vid sidan av huvudjobbet. Personlig teknisk support erbjuds inte, och nya funktioner och rättelser släpps i takt med att tid och ork finns. Du kan diskutera appen och dela idéer i fliken Discussions.
<!-- README_SUPPORT_END -->

---

## Tiếng Việt

**Hình nền động gốc miễn phí cho macOS 13+ (Apple Silicon và Intel) — không quảng cáo, không đăng ký, không giới hạn.**

- **Hình nền video 4K** với giải mã phần cứng AVFoundation.
- **Nhiều màn hình và toàn cảnh** — video riêng cho từng màn hình hoặc panorama trải khắp các màn hình.
- **Tiện ích** — đồng hồ kim/số, thời tiết kèm dự báo theo giờ, tỷ giá ngoại tệ và tiền mã hóa (USD, EUR, CNY, BTC, ETH).
- **Trình bảo vệ màn hình toàn màn hình** và **tự động tạm dừng thông minh** (pin, ứng dụng toàn màn hình, khóa máy, chuyển Spaces).
- **Tiêu thụ CPU và pin thấp** — dừng kết xuất khi ẩn, giới hạn 30 Hz.

**Tải xuống:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Lần chạy đầu:** mở DMG và chạy `FastInstall.command`, hoặc kéo ứng dụng vào *Applications*; nếu Gatekeeper chặn: *System Settings → Privacy & Security → Open Anyway*.

**Ủng hộ:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Về dự án và hỗ trợ

LiveWallpaper Lite là dự án cá nhân miễn phí của một tác giả, được tạo và phát triển trong thời gian rảnh ngoài công việc chính. Không có hỗ trợ kỹ thuật cá nhân, và các tính năng mới cùng bản sửa lỗi được phát hành khi có thời gian và sức lực. Bạn có thể thảo luận về ứng dụng và chia sẻ ý tưởng trong thẻ Discussions.
<!-- README_SUPPORT_END -->

---

## ไทย

**วอลเปเปอร์มีชีวิตแบบเนทีฟฟรีสำหรับ macOS 13+ (Apple Silicon และ Intel) — ไม่มีโฆษณา ไม่มีสมาชิก ไม่มีข้อจำกัด**

- **วอลเปเปอร์วิดีโอ 4K** ถอดรหัสด้วยฮาร์ดแวร์ผ่าน AVFoundation
- **หลายจอและพาโนรามา** — วิดีโอแยกแต่ละจอ หรือพาโนรามาคร่อมทุกจอ
- **วิดเจ็ต** — นาฬิกาเข็ม/ดิจิทัล พยากรณ์อากาศรายชั่วโมง อัตราแลกเปลี่ยนและคริปโต (USD, EUR, CNY, BTC, ETH)
- **สกรีนเซฟเวอร์เต็มจอ** และ **หยุดอัตโนมัติอัจฉริยะ** (แบตเตอรี่ แอปเต็มจอ ล็อกหน้าจอ สลับ Spaces)
- **ใช้ CPU และแบตเตอรี่ต่ำ** — หยุดเรนเดอร์เมื่อซ่อน และจำกัด 30 Hz

**ดาวน์โหลด:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **เปิดครั้งแรก:** เปิด DMG แล้วรัน `FastInstall.command` หรือลากแอปไปที่ *Applications*; หาก Gatekeeper บล็อก: *System Settings → Privacy & Security → Open Anyway*

**สนับสนุน:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### เกี่ยวกับโครงการและการสนับสนุน

LiveWallpaper Lite เป็นโครงการส่วนตัวฟรีของนักพัฒนาคนเดียว สร้างและพัฒนาในช่วงเวลาว่างจากงานประจำ ระบบไม่มีการให้ความช่วยเหลือทางเทคนิคส่วนบุคคล และฟีเจอร์ใหม่กับการแก้ไขจะเผยแพร่เมื่อมีเวลาและกำลังเพียงพอ คุณสามารถพูดคุยเกี่ยวกับแอปและแบ่งปันไอเดียได้ในแท็บ Discussions
<!-- README_SUPPORT_END -->

---

## Bahasa Indonesia

**Wallpaper hidup native gratis untuk macOS 13+ (Apple Silicon dan Intel) — tanpa iklan, langganan, atau batasan.**

- **Wallpaper video 4K** dengan dekode perangkat keras AVFoundation.
- **Multi-monitor dan panorama** — video terpisah untuk tiap layar atau panorama di semua layar.
- **Widget** — jam analog/digital, cuaca dengan prakiraan per jam, kurs mata uang dan kripto (USD, EUR, CNY, BTC, ETH).
- **Screensaver layar penuh** dan **jeda otomatis cerdas** (baterai, aplikasi layar penuh, kunci, ganti Spaces).
- **Konsumsi CPU dan baterai rendah** — rendering berhenti saat tersembunyi, batas 30 Hz.

**Unduh:** [LiveWallpaper-Lite-v1.0.58.dmg](https://yandex.ru/d/z05KZH2YAGP1Ag) · **Peluncuran pertama:** buka DMG dan jalankan `FastInstall.command`, atau seret aplikasi ke *Applications*; jika Gatekeeper memblokir: *System Settings → Privacy & Security → Open Anyway*.

**Dukung:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

<!-- README_SUPPORT_START -->
### Tentang proyek dan dukungan

LiveWallpaper Lite adalah proyek pribadi gratis dari satu penulis, yang dibuat dan dikembangkan pada waktu luang di luar pekerjaan utama. Dukungan teknis pribadi tidak disediakan, dan fitur baru serta perbaikan dirilis sesuai ketersediaan waktu dan tenaga. Anda dapat mendiskusikan aplikasi dan berbagi ide di tab Discussions.
<!-- README_SUPPORT_END -->

---

## License & author

LiveWallpaper Lite is free to download and use. No ads, no subscriptions, no feature gating.

**Support:** [Lava.top](https://app.lava.top/2956676438?tabId=donate) · [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru)

**Author:** NBAIIIKA · **Email:** [nbaiiika@mail.ru](mailto:nbaiiika@mail.ru) · **Version:** 1.0.58 · **Build:** 291226 (29 December 2026)

*Apple, macOS and Mac are trademarks of Apple Inc. This project is not affiliated with Apple.*
