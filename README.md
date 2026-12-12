<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]



<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/skfallin/repo">
    <img src="CydiaIcon.png" alt="Torinz Repo Logo" width="80" height="80">
  </a>

  <h3 align="center">Torinz Repo</h3>

  <p align="center">
    APT repository for rootless iOS jailbreak tweaks, served at <a href="https://repo.torinz.it">repo.torinz.it</a>.
    <br />
    <a href="https://github.com/skfallin/repo#usage"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://repo.torinz.it">View Live Repo</a>
    &middot;
    <a href="https://github.com/skfallin/repo/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/skfallin/repo/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

[![Torinz Repo Screen Shot][product-screenshot]](https://repo.torinz.it)

Torinz Repo is a static APT repository hosting rootless (`iphoneos-arm64`) jailbreak tweaks by [skfallin](https://github.com/skfallin), served at [https://repo.torinz.it](https://repo.torinz.it) for Sileo and Zebra.

A single Python build script (`build.py`) downloads `.deb` packages attached to published GitHub Releases from the repositories listed in `sources.txt` (along with any local `.deb` files in `debs/`), generates compressed APT package indexes and the `Release` file, builds native Sileo JSON depictions and HTML web depictions, and populates the interactive pixel maze landing page (`maze.html`) into `_site/`.

A GitHub Actions workflow (`.github/workflows/deploy.yml`) runs `build.py` on every push to `main`, on manual dispatch, and every 15 minutes on a schedule. Pushes always deploy to GitHub Pages; scheduled runs compare the generated `Packages` index against the live one and deploy only when the package list changed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [![Python][Python-badge]][Python-url]
* [![Debian dpkg][Dpkg-badge]][Dpkg-url]
* [![HTML5][HTML5-badge]][HTML5-url]
* [![JavaScript][JavaScript-badge]][JavaScript-url]
* [![GitHub Actions][GitHubActions-badge]][GitHubActions-url]
* [![GitHub Pages][GitHubPages-badge]][GitHubPages-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

To install tweaks on a jailbroken device:
* A rootless (`iphoneos-arm64`) jailbroken iOS device with [Sileo](https://getsileo.app/) or [Zebra](https://getzbra.com/)

To build the repository locally:
* Python 3 (standard library only, no third-party Python dependencies)
* `dpkg` (provides `dpkg-scanpackages` and `dpkg --compare-versions`)
  * macOS:
    ```sh
    brew install dpkg
    ```
  * Debian / Ubuntu:
    ```sh
    sudo apt-get update && sudo apt-get install -y dpkg-dev
    ```
* Internet access to download release `.deb` assets from GitHub (optionally set `GITHUB_TOKEN` to avoid the 60 requests/hour anonymous GitHub API rate limit)

### Installation

#### Add the repository in Sileo or Zebra

1. Add the following source URL in Sileo or Zebra:
   ```text
   https://repo.torinz.it/
   ```
2. Alternatively, open [https://repo.torinz.it](https://repo.torinz.it) on your device and tap **Add to Sileo** or **Add to Zebra**.

#### Build the repository locally

1. Clone the repository:
   ```sh
   git clone https://github.com/skfallin/repo.git
   cd repo
   ```
2. Run the build script:
   ```sh
   python3 build.py
   ```
   The generated APT repository and static site are written to `_site/`.
3. Optional: preview the generated site locally:
   ```sh
   python3 -m http.server 8000 --directory _site
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

### Publishing a tweak

#### Automatic (via GitHub Releases)

1. In the tweak's own GitHub repository, publish a GitHub Release with the `.deb` file attached.
2. Within about 15 minutes, the scheduled workflow picks it up and publishes it to `https://repo.torinz.it`. Every `.deb` from every published release (pre-releases included, drafts excluded) of the repositories in `sources.txt` is served, while the depiction pages and landing page display the newest version (compared via `dpkg --compare-versions`).

* **Add a new tweak repository:** append its `owner/repo` line to `sources.txt` and push to `main`.
* **Deploy without waiting:** trigger the workflow manually with GitHub CLI:
  ```sh
  gh workflow run deploy.yml -R skfallin/repo
  ```

#### Manual fallback

A `.deb` without a GitHub Release can still be placed inside `debs/` and pushed by hand.

### Tweak page extras

Optional per-tweak assets live in `tweaks/<Package>/`, where `<Package>` matches the `Package` field in the `.deb` control file:

* `icon.png`: square icon shown in the package list and landing page (falls back to `CydiaIcon.png`)
* `banner.png`: wide header image (keep important content in the middle ~60%, since Sileo crops the sides)
* `description.md`: long description in Markdown (falls back to the control file `Description` field)
* `screenshots/`: `.png`, `.jpg`, or `.jpeg` images, shown in filename order

Anything missing is simply left out. Note that `build.py` asserts every folder in `tweaks/` matches a package present in `debs/` or fetched from releases.

### Landing page (`maze.html`)

The landing page is a pixel maze game defined in `maze.html`; `build.py` injects the package metadata and direct package cards into it when generating `_site/index.html`. Visitors can explore the maze with arrow keys, WASD, or swipe gestures to discover each tweak, generate a new maze, toggle the background music and sound effects (`sfx/`), or expand **Skip the maze** for direct links to every depiction page.

### How `build.py` works

Running `python3 build.py` recreates `_site/` from scratch:

1. Copies `debs/` into `_site/debs/`.
2. Reads `sources.txt` and fetches every `.deb` attached to published GitHub Releases (pre-releases included, drafts excluded), verifying asset `sha256` digests when provided by the GitHub API.
3. Copies `CydiaIcon.png`, `sfx/`, and `tweaks/` (if present) into `_site/`.
4. Runs `dpkg-scanpackages -m debs /dev/null`, parses all package stanzas, verifies each `Filename` exists, and injects `Depiction`, `SileoDepiction`, and `Icon` fields.
5. Writes `Packages` along with `Packages.gz`, `Packages.bz2`, and `Packages.xz`.
6. Generates `Release` with repository metadata (`Origin`, `Label`, `Suite: stable`, `Codename: torinz`, `Architectures: iphoneos-arm64`, `Components: main`) and `MD5Sum` and `SHA256` checksums for all index files.
7. Selects the latest version of each package via `dpkg --compare-versions`, verifies every folder in `tweaks/` matches a package, and generates `depictions/<Package>.json` (Sileo native depiction), `depictions/<Package>.html` (web depiction rendered client-side with Marked), and `index.html` from `maze.html`.
8. Re-parses `_site/Packages` as a self-check to confirm the package count matches.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Roadmap

See the [open issues](https://github.com/skfallin/repo/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. If you have a suggestion or fix, fork the repo and open a pull request, or open an issue with the `enhancement` label.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors:

<a href="https://github.com/skfallin/repo/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/repo" alt="contrib.rocks image" />
</a>



<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information. Audio assets in `sfx/` are CC0 (public domain); see [Acknowledgments](#acknowledgments) for sources and credits.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

* GitHub: [skfallin](https://github.com/skfallin)
* Website: [https://torinz.it](https://torinz.it)
* Project Link: [https://github.com/skfallin/repo](https://github.com/skfallin/repo)
* Live Repository: [https://repo.torinz.it](https://repo.torinz.it)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

Sounds in `sfx/` are CC0 (public domain) from Freesound, found via Openverse, trimmed and normalized:

* `sfx/music.mp3`: [Aesthetic Lofi Loop](https://freesound.org/s/679187/) by Seth_Makes_Sounds (CC0)
* `sfx/pickup.mp3`: [Kalimba A4](https://freesound.org/s/441135/) by nemaavla (CC0)
* `sfx/win.mp3`: [Soft Short App Melody](https://freesound.org/s/619837/) by CogFireStudios (CC0)
* `sfx/step.mp3`: [cartoon pop or drip](https://freesound.org/s/221091/) by AlaskaRobotics (CC0)

Tools and references:

* [Sileo](https://getsileo.app/) (Native Depiction format)
* [Zebra](https://getzbra.com/)
* [dpkg](https://wiki.debian.org/Teams/Dpkg) (`dpkg-scanpackages`)
* [Marked](https://marked.js.org/) (Markdown rendering in HTML depictions)
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/repo.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/repo/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/repo.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/repo/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/repo.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/repo/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/repo.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/repo/issues
[license-shield]: https://img.shields.io/github/license/skfallin/repo.svg?style=for-the-badge
[license-url]: https://github.com/skfallin/repo/blob/main/LICENSE
[product-screenshot]: images/screenshot.png
[Python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[Dpkg-badge]: https://img.shields.io/badge/Debian_dpkg-A81D33?style=for-the-badge&logo=debian&logoColor=white
[Dpkg-url]: https://wiki.debian.org/Teams/Dpkg
[HTML5-badge]: https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white
[HTML5-url]: https://developer.mozilla.org/en-US/docs/Web/HTML
[JavaScript-badge]: https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[JavaScript-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[GitHubActions-badge]: https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white
[GitHubActions-url]: https://github.com/features/actions
[GitHubPages-badge]: https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white
[GitHubPages-url]: https://pages.github.com/
