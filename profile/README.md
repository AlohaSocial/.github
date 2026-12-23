<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AlohaSocial/Logos/main/svg/logo-horizontal-on-dark.svg">
    <img src="https://raw.githubusercontent.com/AlohaSocial/Logos/main/svg/logo-horizontal.svg" alt="Aloha Social" height="80">
  </picture>
</p>

<p align="center">
  <strong>Your own social network, on a server you run, connected to the whole open social web.</strong>
</p>

<p align="center">
  <a href="https://aloha.social">Website</a> ·
  <a href="https://aloha.social/get-started/">Get started</a> ·
  <a href="https://directory.aloha.social/">Server directory</a>
</p>

![Aloha Social across different devices](https://github.com/AlohaSocial/social/blob/main/img/mockup.png)

The Aloha Social project releases Beta 1 of its server and of every one of its apps. The final release, Aloha Social 1.0, follows in January 2027.

Aloha Social is a social network built around digital well-being. It is designed to amplify good, fun content instead of the outrage other networks feed on. Text posts, photos, Shorts and video channels live together in one carefully designed app. And it connects to the whole open social web without asking anyone to understand how federation works.

## Repositories

| Repository | What it is | Language | Licence |
|---|---|---|---|
| [social](https://github.com/AlohaSocial/social) | The server. A Nextcloud app that gives every user a Fediverse identity, serves the web app, and optionally hosts Bluesky accounts. | PHP | AGPL-3.0-or-later |
| [Apple](https://github.com/AlohaSocial/Apple) | The client for iPhone, iPad, Mac, Apple Watch, Apple TV and Apple Vision Pro. | Swift | MIT |
| [Android](https://github.com/AlohaSocial/Android) | The client for Android phones, tablets and foldables. | Kotlin | MIT |
| [Qt](https://github.com/AlohaSocial/Qt) | The desktop client for Linux, Windows and macOS. | C++ / Qt | GPL-3.0-or-later |
| [cli](https://github.com/AlohaSocial/cli) | `aloha`, the command-line and full-screen terminal client. | Go | MIT |
| [aloha-directory](https://github.com/AlohaSocial/aloha-directory) | The directory service behind directory.aloha.social: curated server lists and search providers. | PHP | AGPL-3.0-or-later |
| [website](https://github.com/AlohaSocial/website) | The official website at aloha.social, in English and German. | Hugo | |
| [Logos](https://github.com/AlohaSocial/Logos) | Logo, mark and icon files, colour tokens and brand guidelines. | | |

The apps and the CLI speak the standard Mastodon client API, so they also work with Mastodon, GoToSocial, Akkoma and any other server that offers it. Against an Aloha Social server they go further and unlock Photos, Videos, Shorts, collections, stories, news, attachments from Nextcloud Files and the shared break reminder.

## Contributing

Issues and pull requests are welcome in each repository. Pick the repository for the platform you want to work on and read its README first; each one documents how to build it and which checks CI runs. The website and the server are also where translations and documentation changes start.
