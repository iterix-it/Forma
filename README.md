<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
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
  <a href="https://github.com/iterix-it/Forma">
    <img src="Assets/icon.png" alt="Forma Logo" width="80" height="80">
  </a>

  <h3 align="center">Forma</h3>

  <p align="center">
    A minimal native macOS viewer for opening and reading files, documents, tables, images, and web content through Apple frameworks.
    <br />
    <a href="#usage"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/iterix-it/Forma/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/iterix-it/Forma/issues/new?labels=enhancement">Request Feature</a>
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
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#reading-and-navigation">Reading and Navigation</a></li>
        <li><a href="#project-structure">Project Structure</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![Forma Banner][product-screenshot]](https://github.com/iterix-it/Forma)

<img src="images/screenshot.png" alt="Forma showing a Markdown document" width="720">

Forma is a minimal native macOS viewer for opening and reading different kinds of content through Apple frameworks. It is built as a Swift Package Manager application using Swift and SwiftUI, with native viewers for common formats:

- PDF files through PDFKit
- Web pages through WebKit
- CSV and TSV files through an AppKit table view
- Text and Markdown through native SwiftUI and AppKit views
- Images through native image rendering
- RTF and system-supported files through Quick Look

### Key Features

- Open files with the native file picker or Finder "Open With Forma"
- Drag and drop single or multiple local files into the window
- Open web pages from a URL
- Detect file types automatically and configure default macOS file associations
- Search PDF, CSV, text, and Markdown content with result navigation
- Share the opened item directly from the viewer toolbar
- Persist recent files across launches, with manual item removal
- Show clear loading, unsupported, and retriable error states
- Use native macOS styling, materials, toolbars, zoom controls, and Dark/Light mode behavior

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![Swift][Swift-badge]][Swift-url]
* [![SwiftUI][SwiftUI-badge]][SwiftUI-url]
* [![macOS][macOS-badge]][macOS-url]
* [![AppKit][AppKit-badge]][AppKit-url]
* [![PDFKit][PDFKit-badge]][PDFKit-url]
* [![WebKit][WebKit-badge]][WebKit-url]
* [![Quick Look][QuickLook-badge]][QuickLook-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

Forma is a Swift Package Manager macOS app. Follow the steps below to build, package, and test it locally.

### Prerequisites

- macOS 14 (Sonoma) or newer
- Swift 6 toolchain (a full Xcode installation is required if Command Line Tools cannot compile SwiftUI)

### Installation

To just use the app, download the latest DMG from [GitHub Releases](https://github.com/iterix-it/Forma/releases/latest). To build from source:

1. Clone the repository:
   ```sh
   git clone https://github.com/iterix-it/Forma.git
   cd Forma
   ```
2. Build the Swift package:
   ```sh
   swift build
   ```
3. Build and launch the app bundle locally:
   ```sh
   ./script/build_and_run.sh
   ```
4. Optional packaging and verification commands:
   - Build and verify the app bundle, signature, and bundled resources without opening a window:
     ```sh
     ./script/build_and_run.sh --verify
     ```
   - Create an optimized, locally ad-hoc signed Release app bundle:
     ```sh
     ./script/build_and_run.sh --release
     ```
   - Run the automated regression test suite:
     ```sh
     swift test
     ```

#### Packaging and Environment Notes

- The app bundle is written to `dist/Forma.app`. Packaging uses staging and leaves the current bundle intact if compilation or verification fails.
- Run mode opens a new instance without terminating other instances.
- Local builds target the current host architecture and are ad-hoc signed, not notarized or published automatically. macOS Gatekeeper may show a warning the first time you open an ad-hoc signed build.
- CI runs `swift test`, verifies a Release bundle on a macOS runner, and checks the packaging script syntax. A build targeting macOS 14 does not replace runtime testing on that OS.
- If Command Line Tools cannot compile SwiftUI, select a complete Xcode installation for the command. `script/build_and_run.sh` supports `FORMA_SWIFT_BIN` and `FORMA_SCRATCH_PATH` overrides; `DEVELOPER_DIR` and `SDKROOT` must refer to the same installation. `FORMA_DISABLE_SWIFTPM_SANDBOX=1` is available for hosts where SwiftPM's nested sandbox cannot run (off by default).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

Open Forma and select a file with the file picker, drop files onto the window, open a URL, or right-click a supported file in Finder and choose **Open With > Forma**.

### Reading and Navigation

- **Text encoding**: Supports UTF-8 and BOM-marked UTF-16/32. Legacy Windows-1252 is used as an explicit fallback with a notice; convert ambiguous files to UTF-8 for reliable interpretation.
- **CSV and TSV**: CSV uses commas and TSV uses tabs. The first record is treated as the header. Other dialects and headerless mode are not automatically inferred.
- **Table preview limits**: Table previews contain at most 2,000 data rows. Search filters that preview only. Parsing stops after the extra record needed to detect truncation.
- **Input size limits**: Text reads are limited to 8 MiB. CSV scanning is limited to 32 MiB, 512 columns, and 1 MiB per field. Oversized input reports an error instead of silently dropping data.
- **Images**: Images use a bounded preview of up to 4,096 pixels on the longest side, with a 64 MiB source-file limit. Very large images may therefore be downsampled.
- **RTF and Quick Look**: RTF uses the system Quick Look viewer. Quick Look format support depends on the installed macOS preview providers.
- **Search and shortcuts**: Text and Markdown search highlights the displayed text. `Return` or `Command-G` selects the next result; `Shift-Command-G` selects the previous result. Highlighted results are limited to 10,000. PDF search uses the same navigation shortcuts.
- **Markdown code blocks**: Right-click a Markdown code block and choose **Copy Block** to copy the code without its language label. Continuous text selection remains available.
- **Markdown coverage**: Supports headings, paragraphs, lists, checklists, quotes, fenced code, and dividers. It is not a complete CommonMark renderer; tables and inline images are not implemented.
- **Reload and batch navigation**: `Command-R` reloads the current file, including changes made by another app. `File -> Next File` / `Previous File` navigates a batch opened from Finder or dropped into Forma.
- **Recents and file associations**: Right-click a recent item to remove it. `Forma -> Default File Types` reopens association setup; changing defaults requires an explicit selection in that dialog.

### Project Structure

- `Sources/Forma/App`: app entrypoint
- `Sources/Forma/Models`: content models and format metadata
- `Sources/Forma/Stores`: app state
- `Sources/Forma/Services`: file loading and content detection
- `Sources/Forma/Views`: SwiftUI, AppKit, WebKit, and PDFKit viewers
- `Tests/FormaTests`: automated regression tests
- `script/build_and_run.sh`: build, bundle packaging, signing, and verification script

For release history and recent changes, see [CHANGELOG.md](CHANGELOG.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Native viewers for PDF, Web, CSV/TSV, Text, Markdown, Images, and Quick Look (including RTF)
- [x] Finder "Open With Forma" integration and configurable default file types
- [x] Bounded background loading, in-document search, and batch file navigation
- [x] Automated regression test suite and macOS CI workflow
- [ ] Developer ID signing and macOS notarization for DMG distribution
- [ ] Runtime smoke testing on macOS 14 and Intel hardware
- [ ] Additional CSV dialects (such as semicolon delimiters) and headerless mode
- [ ] Expanded Markdown rendering (tables and inline images)

See the [open issues](https://github.com/iterix-it/Forma/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. If you have a suggestion or bug fix, fork the repository and open a pull request, or open an issue with the appropriate label.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/your-feature`)
3. Commit your Changes (`git commit -m 'Add your feature'`)
4. Push to the Branch (`git push origin feature/your-feature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors:

<a href="https://github.com/iterix-it/Forma/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=iterix-it/Forma" alt="contrib.rocks image" />
</a>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

- GitHub: [skfallin](https://github.com/skfallin)
- Website: [torinz.it](https://torinz.it)
- Project Link: [https://github.com/iterix-it/Forma](https://github.com/iterix-it/Forma)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

- [Apple Developer Documentation](https://developer.apple.com/documentation/) (SwiftUI, AppKit, PDFKit, WebKit, Quick Look)
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/iterix-it/Forma.svg?style=for-the-badge
[contributors-url]: https://github.com/iterix-it/Forma/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/iterix-it/Forma.svg?style=for-the-badge
[forks-url]: https://github.com/iterix-it/Forma/network/members
[stars-shield]: https://img.shields.io/github/stars/iterix-it/Forma.svg?style=for-the-badge
[stars-url]: https://github.com/iterix-it/Forma/stargazers
[issues-shield]: https://img.shields.io/github/issues/iterix-it/Forma.svg?style=for-the-badge
[issues-url]: https://github.com/iterix-it/Forma/issues
[license-shield]: https://img.shields.io/github/license/iterix-it/Forma.svg?style=for-the-badge
[license-url]: https://github.com/iterix-it/Forma/blob/main/LICENSE
[product-screenshot]: Assets/Marketing/FormaBanner.jpg
[Swift-badge]: https://img.shields.io/badge/Swift_6-F05138?style=for-the-badge&logo=swift&logoColor=white
[Swift-url]: https://www.swift.org/
[SwiftUI-badge]: https://img.shields.io/badge/SwiftUI-0071E3?style=for-the-badge&logo=swift&logoColor=white
[SwiftUI-url]: https://developer.apple.com/xcode/swiftui/
[macOS-badge]: https://img.shields.io/badge/macOS_14%2B-000000?style=for-the-badge&logo=apple&logoColor=white
[macOS-url]: https://www.apple.com/macos/
[AppKit-badge]: https://img.shields.io/badge/AppKit-1D1D1F?style=for-the-badge&logo=apple&logoColor=white
[AppKit-url]: https://developer.apple.com/documentation/appkit
[PDFKit-badge]: https://img.shields.io/badge/PDFKit-1D1D1F?style=for-the-badge&logo=apple&logoColor=white
[PDFKit-url]: https://developer.apple.com/documentation/pdfkit
[WebKit-badge]: https://img.shields.io/badge/WebKit-1D1D1F?style=for-the-badge&logo=safari&logoColor=white
[WebKit-url]: https://developer.apple.com/documentation/webkit
[QuickLook-badge]: https://img.shields.io/badge/Quick_Look-1D1D1F?style=for-the-badge&logo=apple&logoColor=white
[QuickLook-url]: https://developer.apple.com/documentation/quicklook
