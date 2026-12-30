# SmartRSS-Windows

SmartRSS for Windows is now officially available on the **Microsoft Store** and via **winget**. Existing users on the portable GitHub Releases build are recommended to switch to one of these official channels for automatic updates and a cleaner install/uninstall experience.

* [💻 Download for Windows (Microsoft Store)](https://apps.microsoft.com/detail/9n4b5dxrkrm7)
* [🍎 Download for iOS/macOS](https://apps.apple.com/app/smartrss-ai-rss-reader/id6749771900)
* [🤖 Download for Android](https://play.google.com/store/apps/details?id=com.vinsonguo.flutter_rss_reader)
* [💻 Download for Linux](https://github.com/VinsonGuo/SmartRSS-Linux/releases)

## Installation (Recommended)

### Option 1: Microsoft Store

Install directly from the [Microsoft Store](https://apps.microsoft.com/detail/9n4b5dxrkrm7) to receive automatic background updates.

### Option 2: winget (Windows Package Manager)

Run the following command in PowerShell or Command Prompt:

```powershell
winget install --id 9N4B5DXRKRM7 --source msstore
```

> **Switching from GitHub Releases?** We recommend migrating to the Microsoft Store or `winget` version so you no longer need to manually download and extract updates. Before switching, you can back up your subscriptions and settings via **Settings → Import & Export**.

## Portable Build (GitHub Releases)

If you still prefer the manual portable archive from [GitHub Releases](https://github.com/VinsonGuo/SmartRSS-Windows/releases):

1. Unzip `Release.zip`
2. Open the `Release` folder and double-click `SmartRSS.exe`

## Release RSS feed

https://github.com/VinsonGuo/SmartRSS-Windows/releases.atom

## Font issues

If you experience text rendering issues with Chinese, Korean, or other languages, please follow these steps to fix them:

### Font Fix Guide

- Go to Settings.
- Open Color & Style.
- Click Font Settings in the top-left corner.
- Select Set Custom Font.
- Choose Noto Sans SC, Noto Sans TC, Noto Sans KR, or any other suitable font.
- Enable Apply Font Globally.

## Screenshots

![ScreenShot_2026-07-16_214954_022.png](screenshots/ScreenShot_2026-07-16_214954_022.png)
![ScreenShot_2026-07-16_215044_164.png](screenshots/ScreenShot_2026-07-16_215044_164.png)
![ScreenShot_2026-07-16_215059_867.png](screenshots/ScreenShot_2026-07-16_215059_867.png)
![ScreenShot_2026-07-16_215203_905.png](screenshots/ScreenShot_2026-07-16_215203_905.png)
![ScreenShot_2026-07-16_215216_771.png](screenshots/ScreenShot_2026-07-16_215216_771.png)
![ScreenShot_2026-07-16_215232_766.png](screenshots/ScreenShot_2026-07-16_215232_766.png)
![ScreenShot_2026-07-16_215245_005.png](screenshots/ScreenShot_2026-07-16_215245_005.png)

--------------

In today's information-rich world, staying updated with your favorite blogs, news sites, and content creators can be overwhelming. That's why I'm excited to introduce **SmartRSS** - an AI-powered RSS reader that revolutionizes how you discover, organize, and consume content across all your devices.

## What Makes SmartRSS Special?

SmartRSS isn't just another RSS reader. It's a comprehensive, cross-platform content aggregation platform designed as a **true platform-agnostic hub**. Access and manage your unified feeds from **any device—be it Android, iOS, macOS, or Windows**—all through a single, beautifully designed and consistent interface.

### ✨AI Actions

<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-57-21-00_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="AI Actions"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
<img src="https://vinsonguo.github.io/assets/img/smartrss/IMG_7338.jpeg" alt="Reading Interface"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

The platform empowers users to fully customize AI actions through tailored prompts, seamlessly integrating with major AI providers like OpenAI, Anthropic, and Google Cloud AI. By designing precise instructions, users can leverage these services to perform a wide range of custom tasks—such as generating smart summaries, executing accurate translations, extracting key phrases, analyzing sentiments, or even creating structured data from unstructured text. This flexibility ensures that AI workflows are not only efficient and scalable but also perfectly aligned with specific user needs, enabling both technical and non-technical users to harness advanced AI capabilities without constraints.


<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-53-15-36_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="Customized AI Actions"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-56-43-67_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="AI Providers"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

Unlock deeper insights at a glance. Move beyond isolated articles and let our advanced AI analyze your feed. SmartRSS can intelligently group up to 100 articles based on their topics, narratives, or underlying connections.

### 🔄 Universal Sync & Integration

<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-54-14-82_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="Universal Sync & Integration"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-59-13-21_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="Universal Sync & Integration"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

Never lose an update. SmartRSS serves as the central hub for all your feeds, supporting robust **multi-account synchronization** with virtually any backend service, including:

* **Self-hosted:** FreshRSS, Miniflux
* **Cloud Services:** Feedbin, Bazqux
* **Legacy API:** Google Reader API Compatibility

This makes transition seamless and gives you unparalleled freedom in managing your content sources.

### 🌐 Multi-Platform Content Support

One of SmartRSS's standout features is its extensive platform support. The app seamlessly integrates with:

[//]: # (![Add Feed Interface]&#40;https://vinsonguo.github.io/assets/img/smartrss/IMG_7335.jpeg&#41;)

<img src="https://vinsonguo.github.io/assets/img/smartrss/IMG_7335.jpeg" alt="Add Feed Interface"
style="max-width: 300px; height: auto; display: block; margin: 20px auto; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">


- **Traditional Blogs & Websites** - Classic RSS feeds
- **Medium Publications** - Follow your favorite writers
- **Mastodon Profiles** - Stay connected with the decentralized social web
- **Bluesky Profiles** - Keep up with the newest social platform
- **Substack Newsletters** - Never miss important newsletters
- **YouTube Channels** - Get notified of new videos
- **Reddit Communities** - Track discussions that matter to you

This unified approach means you can follow all your favorite content creators and sources from a single app, regardless of which platform they use.

### 🎨 Personalized Experience

SmartRSS puts customization at your fingertips with extensive theming options:

[//]: # (![Theme Customization]&#40;https://vinsonguo.github.io/assets/img/smartrss/IMG_7336.jpeg&#41;)

<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/IMG_7336.jpeg" alt="Theme Customization"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
<img src="https://vinsonguo.github.io/assets/img/smartrss/IMG_7340.jpeg" alt="Theme Customization"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

- **1000+ Fonts** - Provide 1000+ fonts
- **Dynamic Color Themes** - Choose from 12 beautiful color options
- **Adaptive Color Schemes** - Multiple style options including Tonal Spot, Fidelity, Neutral, Vibrant, and Expressive
- **Smart UI Adaptation** - The interface adapts to your preferences for optimal readability

### 📖 Superior Reading Experience

The app provides a clean, distraction-free reading experience with:

<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-55-32-81_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="Feeds Hub"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-55-49-67_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="Article List"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>

- **Clean Article Layout** - Focus on content without distractions
- **Smart Content Parsing** - Properly formatted articles with images and multimedia
- **Quick Actions** - Easy sharing, bookmarking, and navigation
- **Responsive Design** - Optimized for different screen sizes

### 🚀 Quick Setup & Discovery

Getting started with SmartRSS is incredibly easy. The app includes:

- **Quick Examples** - Pre-configured feeds for popular sites like TechCrunch, Medium, YouTube channels, and more
- **Intelligent Feed Detection** - Just paste a URL and let SmartRSS find the right feed
- **Group Organization** - Organize your feeds into custom categories

<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/IMG_7335.jpeg" alt="Feeds Hub"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-55-32-81_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="Feed List"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>


### 🎧 Immersive Audio Experience

Turn reading into listening. SmartRSS features a powerful **built-in audio player** that transforms your content consumption:

* **Custom TTS (Text-to-Speech):** Choose from multiple, high-quality voices and engines to have any article read aloud to you. Fully customizable for speed, pitch, and language.
* **Native Podcast Support:** Subscribe, manage, and play podcast episodes directly within the app, with automatic episode fetching and background playback.
* **Universal Play Queue:** Seamlessly mix and queue articles (via TTS) and podcast episodes into a single, continuous playback list for a unified listening workflow.

<p>
<img src="https://vinsonguo.github.io/assets/img/smartrss/Screenshot_2025-12-24-10-58-50-55_bb53aaa59eb1f897861a3c681a6c04b4.jpg" alt="TTS"
style="max-width: 200px; height: auto; margin: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</p>
---
