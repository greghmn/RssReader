# RSS Reader

A free and open-source desktop feed reader for RSS and Atom, built with C#, .NET, Avalonia UI, and SQLite.

RSS Reader provides a straightforward way to subscribe to feeds, discover and read articles, preserve retrieved content, and manage your reading history without relying on a centralized service or creating a user account.

The project is currently in beta. Its core functionality is operational, but development, testing, and refinement are ongoing.

## Table of Contents

- [Project Goals](#project-goals)
- [Features](#features)
- [Installation](#installation)
- [System Requirements](#system-requirements)
- [Usage](#usage)
- [Data Storage and Privacy](#data-storage-and-privacy)
- [Known Limitations](#known-limitations)
- [Versioning](#versioning)
- [Future Plans](#future-plans)
- [Building from Source](#building-from-source)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Project Goals

RSS Reader is intended to become more than a means of displaying syndicated content. Its development is guided by several broader principles.

### User Autonomy

Users should retain control over what they read, how they organize information, and how they interact with the software. Access to these capabilities should not depend on maintaining an account with a centralized service.

### Preservation

Information should not be discarded merely because it is no longer present at its original source.

RSS Reader retains previously retrieved articles when feeds are refreshed. Removing a subscription does not automatically erase its archived articles or their associated reading states.

### Reversibility

Where reasonably possible, operations should be reversible or non-destructive. Actions with permanent consequences should be deliberate and clearly distinguishable from ordinary operations.

### Privacy

The application aims to minimize unnecessary collection and disclosure of information. Its core functionality relies on local storage and direct retrieval of feeds rather than a centralized application backend.

Privacy is a design objective, not an unconditional guarantee of anonymity or security.

### Openness and Interoperability

Open standards, accessible source code, and portable data formats help users retain control over their information and reduce dependence on any particular application or service.

### Transparency

Users should be able to understand what the application is doing, what information it stores, and what happens when an operation succeeds or fails.

### Accessibility and Education

Software should be approachable without requiring users to understand its underlying implementation. At the same time, users interested in learning more should have opportunities to explore how the software and the technologies it relies upon work.

These principles describe the intended direction of the project. They should not be interpreted as claims that every associated capability has already been implemented.

## Features

### RSS and Atom Support

- Subscribe to RSS and Atom feeds using HTTP or HTTPS URLs.
- Automatically discover feed titles.
- Display article titles, publication dates, summaries, and available content.
- Interpret supported XML namespaces and feed extensions.
- Open original articles in the system's default web browser.
- Report retrieval and parsing failures without unnecessarily discarding previously retrieved content.

### Subscription Management

- Add, remove, and rename subscriptions.
- Assign custom subscription titles.
- Refresh individual subscriptions.
- Refresh subscriptions in the background without changing the currently selected feed.
- Import and export subscriptions using OPML.
- Display unread article counts.
- Display the time of the last successful feed retrieval.

### Reading and Archiving

- Read available feed content directly within the application.
- Manually mark articles as read or unread.
- Preserve reading states across application restarts.
- Retain previously retrieved articles when refreshing feeds.
- Access locally stored articles without an active internet connection.
- Preserve archived articles and reading states after unsubscribing.
- Recover previously retained content by resubscribing to the same feed URL.

### Reliability

- Display progress indicators during supported operations.
- Provide error messages for common network, HTTP, parsing, and storage failures.
- Preserve previously stored content when feed retrieval fails.
- Support retrying failed retrieval operations.
- Distinguish foreground retrieval from background refresh operations.
- Limit the size of retrieved feed responses.

### Privacy and Local Storage

- No account or registration required.
- No centralized synchronization service required.
- Subscriptions, retrieved articles, and reading states are stored locally using SQLite.

See [Data Storage and Privacy](#data-storage-and-privacy) for additional information and limitations.

## Installation

### Windows (x64)

The current official binary distribution targets Windows x64 and is provided as a **framework-dependent application**.

The .NET Runtime is not bundled with the application and must be installed separately.

1. Download the Windows x64 ZIP archive from the repository's GitHub Releases page.
2. Install the [.NET 10 Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), if it is not already installed.
3. Extract the ZIP archive to a directory of your choice.
4. Run `RssReader.App.exe` from the extracted directory.

When downloading the runtime, select **.NET Runtime**, rather than ASP.NET Core Runtime or .NET Desktop Runtime. Installing the .NET SDK also satisfies the runtime requirement, but the SDK is unnecessary unless you intend to build or develop .NET applications.

**Important:** Keep the extracted application files together in their original directory structure. The executable depends on accompanying libraries and other files.

### Updating an Existing Installation

Download and extract the newer release.

Application data is stored separately from the executable and its supporting libraries. Replacing or relocating the application files should therefore not ordinarily remove existing subscriptions, archived articles, or reading states.

Backing up important application data before updating is recommended, particularly while the project remains in beta.

See [Backups and Data Portability](#backups-and-data-portability).

### Removing the Application

The application can be removed by deleting its extracted application directory.

Deleting the application directory does not automatically delete its locally stored application data.

Users wishing to remove retained data should consult [Local Data Storage](#local-data-storage).

### Other Platforms

Official downloadable releases are currently limited to Windows x64.

The application is built using cross-platform technologies, but this does not mean that every platform supported by those technologies is currently supported by RSS Reader.

Additional operating systems and architectures are intended targets for future development. No release dates or guarantees of availability are currently provided.

## System Requirements

The following specifications are preliminary estimates rather than independently verified minimum or recommended requirements.

Actual resource usage and compatibility may vary according to the operating system, hardware configuration, number of subscriptions, size of feeds, and amount of locally retained content.

| Component | Minimum (estimated) | Recommended (estimated) |
|---|---|---|
| Operating system | Windows 10 22H2, 64-bit | Windows 11, 64-bit |
| Processor | Dual-core x64, approximately 1.5 GHz | Dual-core x64 or better, approximately 2 GHz or faster |
| Memory | 2 GB total system RAM | 4 GB or more |
| Graphics | Dedicated GPU not expected to be necessary | Dedicated GPU not expected to be necessary |
| Storage | Approximately 250 MB for application files | Additional space for retained content |
| Display resolution | 1280 × 720 suggested | 1366 × 768 or higher |
| Internet connection | Required for online retrieval | Broadband recommended |
| Runtime | .NET 10 Runtime, Windows x64 | .NET 10 Runtime, Windows x64 |

### Additional Considerations

**Operating system compatibility:** Windows 10 22H2 is an intended compatibility target. However, Windows 10 reached the end of its general support lifecycle in October 2025. Application compatibility does not imply that an operating system continues to receive general security updates or manufacturer support.

**Runtime dependency:** Official binary distributions require a compatible .NET 10 Runtime. The full .NET SDK is not required to run the application.

**Graphics:** Avalonia supports software rendering. A dedicated graphics processor should not be necessary, although compatibility with every graphics configuration, driver, and rendering environment is not guaranteed.

**Display:** The application enforces a minimum window size of 640 × 480 device-independent pixels. Actual screen-space requirements depend on display scaling and operating system settings.

**Storage:** Estimated application size excludes the separately installed runtime and locally retained application data. Storage requirements will increase as additional content is archived.

**Internet connectivity:** An internet connection is necessary to retrieve feeds and access external online resources. Previously retrieved content may remain accessible offline.

## Usage

### Adding a Subscription

1. Click **Add subscription** in the subscriptions pane.
2. Enter the URL of an RSS or Atom feed.
3. Optionally, enter a custom subscription title.
4. Confirm the operation.

If no custom title is supplied, RSS Reader attempts to discover the feed's title automatically.

If automatic title discovery fails, the feed URL is used as a fallback title. A temporarily unavailable feed can therefore still be added as a subscription.

### Reading Articles

1. Select a subscription from the subscriptions list.
2. Select an article from the article list.
3. Read its available content in the reading pane.

RSS Reader displays the content supplied by the feed publisher. Some feeds provide complete articles, while others provide only summaries or excerpts.

Use **Open original article** to visit the original webpage when a supported article URL is available.

### Refreshing a Feed

Select a subscription and click **Refresh** above the article list.

The application retrieves available articles and updates locally stored content. Previously retrieved articles are retained even if they are no longer included in the feed's current response.

If retrieval fails, previously stored articles remain available, subject to the availability of local storage.

The **Last Retrieved** timestamp indicates the most recent successful feed retrieval.

### Refreshing a Feed in the Background

Right-click a subscription and choose **Refresh** from its context menu.

This allows a subscription to be refreshed without changing the feed or article currently being viewed.

Background refreshes provide their own progress and error information.

### Tracking Reading Progress

Select an article and use **Mark as read** or **Mark as unread** to change its reading status.

Unread articles are visually distinguished in the article list, and subscriptions display their unread article counts.

Reading states are saved locally and retained when the application is closed and reopened.

### Managing Subscriptions

Right-click a subscription to access its context menu.

Available operations include:

- **Refresh:** Retrieve updated feed content.
- **Open feed URL:** Open the subscription's feed URL.
- **Rename:** Change the displayed subscription title.
- **Remove subscription:** Unsubscribe from the feed.

The currently selected subscription can also be removed using the **Remove subscription** button.

**Removing a subscription does not permanently delete its archived articles or reading states.**

Resubscribing to the same feed URL makes previously retained content available again.

### Importing Subscriptions

RSS Reader supports OPML, a commonly used format for transferring subscription lists between feed readers.

1. Click **Import OPML...**.
2. Select an OPML file.
3. Confirm the import.
4. Review the displayed results.

Existing subscriptions are not intentionally duplicated during import.

### Exporting Subscriptions

1. Click **Export OPML...**.
2. Choose a destination for the OPML file.
3. Save the exported subscription list.

OPML exports contain subscription information. They do not include archived articles or reading states.

### Offline Reading

Previously retrieved articles are stored locally and can be accessed without an active internet connection.

To make articles available offline, retrieve their feeds while connected to the internet.

Offline availability is limited to content that has actually been retrieved and stored. RSS Reader does not currently archive entire external webpages or all resources referenced by articles.

## Data Storage and Privacy

RSS Reader is designed around local data storage and minimizing unnecessary disclosure of information.

The application does not require a user account, registration, or submission of personal information to the project developer.

### Local Data Storage

SQLite is used to store application data, including:

- Subscription URLs and titles.
- Subscription metadata and retrieval timestamps.
- Previously retrieved articles and available feed content.
- Article read/unread states.

On Windows, application data is stored in the following directory:

`%LOCALAPPDATA%\RssReader\`

To open this location, enter the path into File Explorer's address bar or the Windows Run dialog (`Win + R`).

Application data is stored independently of the application executable and its accompanying libraries.

Moving, replacing, or deleting application files does not ordinarily remove this data.

### Network Connections

RSS Reader communicates with external servers when retrieving RSS and Atom feeds.

Destination servers may receive information normally associated with HTTP requests, including:

- IP addresses.
- Request headers.
- Requested resource URLs.
- Request timing.

RSS Reader does not provide network anonymity. The privacy practices of external feed publishers and other network services are outside the project's control.

Opening an original article or feed URL launches the corresponding resource through the operating system's configured application, typically a web browser.

Subsequent network communication is subject to the configuration and privacy practices of that application and the destination website.

### Data Retention

RSS Reader takes a deliberately non-destructive approach to previously retrieved content.

Refreshing a feed does not automatically remove articles that are no longer included in the feed.

Removing a subscription does not automatically remove its archived articles or associated reading states.

This allows users to recover previously retained content by resubscribing to the same feed URL.

However, unsubscribing should not be interpreted as permanently deleting all information associated with a subscription.

Dedicated controls for managing and permanently deleting retained content are intended for future development.

### Backups and Data Portability

Subscriptions can be imported and exported using OPML.

An OPML export is useful for transferring subscriptions between compatible applications, but **does not constitute a complete backup of RSS Reader's application data**.

For a more complete local backup:

1. Close RSS Reader.
2. Locate the application-data directory.
3. Copy the entire directory to a safe location.

Backing up the complete directory avoids inadvertently omitting database files or associated SQLite files.

Advanced backup, restoration, and data portability tools are not currently provided through the application's interface.

### Privacy Scope

Local storage reduces the need to disclose information to a centralized application backend.

It does not, by itself, provide:

- Encryption of stored application data.
- Network anonymity.
- Protection against other software with access to the same computer.
- Protection against other users with sufficient access to the stored files.
- Control over the privacy practices of external websites or feed publishers.

Users should take appropriate precautions to protect their devices, network connections, and locally stored information.

The project's objective is to minimize unnecessary collection and disclosure of information to the fullest practical extent, rather than to make guarantees that cannot be supported by the application or its underlying technologies.

## Known Limitations

RSS Reader remains beta software. Although its core functionality is operational and has undergone automated and manual testing, defects and compatibility issues may remain.

### Platform Support

- Official binary distributions currently target Windows x64.
- Linux, macOS, and mobile distributions have not yet been officially tested or packaged.
- Compatibility with alternative architectures, Windows compatibility layers, and every supported operating system configuration is not guaranteed.
- Official binary distributions require a separately installed .NET 10 Runtime.

### Feed Compatibility and Content

- Some feeds contain nonstandard XML, unusual structures, or unsupported extensions that the application may not interpret correctly.
- Individual feed responses are subject to a maximum supported size of 10 MiB.
- Article content is limited to the information provided by the feed publisher.
- Full webpage extraction is not currently supported.
- Embedded media, interactive content, and complex HTML layouts are not rendered as they would appear in a web browser.
- Certain unusual HTTP responses and interrupted transfers may produce general retrieval or parsing errors rather than more specific diagnostic messages.

### Refreshing and Background Operations

- Automatic scheduled refreshes are not currently supported.
- Subscriptions must be refreshed individually.
- Retrieval may take time when a feed server is slow or unresponsive.
- Selecting a subscription while it is being refreshed in the background may initiate an additional retrieval request.
- Conditional HTTP requests using ETag and Last-Modified headers are not currently supported.
- There is no dedicated background-task management interface.

### Archiving and Data Management

- Removing a subscription does not delete previously retained articles or their reading states.
- There is no dedicated interface for permanently deleting individual archived articles or clearing a subscription's stored history.
- Locally retained content may accumulate over time.
- OPML import and export do not transfer archived articles or reading progress.
- There is no built-in synchronization between devices.
- Automatic backups and cloud backups are not currently provided.
- The application does not maintain a comprehensive version history of changes to individual articles.

### Interface and Accessibility

- Some controls and subscription details may require scrolling when the application window is relatively small.
- Keyboard navigation is supported for primary controls and subscription context menus, although focus behavior may vary after certain operations.
- Extensive accessibility testing has not yet been completed.
- Advanced interface customization and configurable keyboard shortcuts are not currently available.

### Other Limitations

- Notifications for newly retrieved articles are not currently provided.
- Application configuration options remain limited.
- A supported end-user command-line interface is not included in official distributions.
- Self-contained Windows builds have been tested but are not currently offered as official distributions pending further licensing review.

## Versioning

RSS Reader uses calendar-based versioning (CalVer) in the following format:

`YYYY.MM.DD-stage`

The date corresponds to the release date, and the suffix indicates the development stage of the release.

Examples:

| Version | Development stage |
|---|---|
| `2026.12.01-alpha` | Early experimental development |
| `2026.12.01-beta` | Functional software undergoing testing and refinement |
| `2026.12.01-rc` | Release candidate |
| `2026.12.01-stable` | Stable release |

This convention is intended to make the age and maturity of a release immediately apparent without requiring distinctions between major, minor, patch, or other categories of changes.

Calendar-based versioning does not, by itself, indicate the extent of changes between releases or guarantee backward compatibility.

Consult the release notes accompanying individual releases for information about changes, compatibility considerations, and known issues.

Earlier releases used a different versioning convention and retain their original version identifiers.

## Future Plans

The following areas represent potential directions for the project. They are not commitments to particular implementation details, release dates, or feature availability.

Development priorities may change as the project evolves.

### Platform Expansion

- Linux distributions.
- macOS distributions.
- Android and other mobile platforms where practical.
- Additional processor architectures.
- Improved platform-specific integration.

### Feed Retrieval and Organization

- Scheduled and automatic feed refreshes.
- Bulk refresh operations.
- Improved background-task management.
- Conditional HTTP requests and more efficient retrieval.
- Additional feed formats and extensions.
- More advanced subscription organization, filtering, and search.
- User-configurable content discovery and organization mechanisms.

### Preservation and Archiving

- More comprehensive article preservation.
- Optional retrieval and archiving of original webpages.
- Article revision and version history.
- Improved handling of duplicate and modified content.
- User-configurable retention policies.
- Explicit and deliberate controls for permanently deleting stored content.
- Improved backup, restoration, and data portability tools.

### Media and Podcasts

- Improved support for feed enclosures.
- Podcast retrieval and playback.
- Optional local preservation of supported media.
- User-configurable media storage and retention policies.

### Feed Creation and Publishing

RSS and Atom are useful not only for consuming information but also for distributing it.

Potential future capabilities include:

- Creating and managing feeds.
- Generating standards-compliant RSS and Atom documents.
- Publishing independently managed feeds.
- Supporting workflows that allow users to distribute their own content without depending on centralized publishing platforms.

### Customization and Extensibility

- More extensive application settings.
- Configurable interface layouts and appearance.
- Customizable keyboard shortcuts.
- A supported command-line interface.
- Extension or add-on mechanisms.
- Integration with other independently developed tools and services.

### Privacy and User Control

- More granular control over network requests.
- Greater visibility into retrieval operations and stored information.
- Additional privacy-related configuration options.
- Improved mechanisms for inspecting, exporting, and deleting locally stored data.
- Optional synchronization mechanisms that preserve user choice and control.

### Education and Documentation

- Integrated guides explaining RSS, Atom, OPML, and related technologies.
- Tutorials for creating and publishing feeds.
- Documentation explaining local storage and archiving behavior.
- Accessible explanations of relevant privacy and networking concepts.
- Developer documentation for contributors and extension authors.

### Longer-Term Direction

The broader aspiration behind RSS Reader is to contribute to an open, interoperable, and independently accessible web.

The project aims to explore ways of helping users discover, organize, preserve, create, and exchange information without unnecessarily surrendering control over their data or relying on centralized intermediaries.

RSS and Atom provide a practical starting point because they are established, open technologies that already enable independent distribution and consumption of information.

The immediate priority, however, remains developing a reliable and useful feed reader.

## Building from Source

RSS Reader is developed using C# and .NET 10, with Avalonia UI for the desktop interface and SQLite for local persistence.

### Prerequisites

Building the application requires the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

The SDK includes the runtime and development tools necessary to restore dependencies, compile the solution, and execute its automated tests.

Visual Studio is not required to build the application using the .NET command-line tools.

### Obtaining the Source Code

Clone this repository using Git, or download and extract a source archive from GitHub.

Open a terminal in the repository's root directory before executing the following commands.

### Restoring Dependencies

    dotnet restore RssReader.slnx

This restores the NuGet packages required by the solution.

An internet connection may be necessary when restoring dependencies for the first time.

### Building the Solution

    dotnet build RssReader.slnx

For an optimized Release build:

    dotnet build RssReader.slnx --configuration Release

### Running the Application

    dotnet run --project RssReader.App/RssReader.App.csproj

To run the application in Release configuration:

    dotnet run --project RssReader.App/RssReader.App.csproj --configuration Release

### Running the Tests

RSS Reader uses xUnit for automated testing.

Run the solution's test suite with:

    dotnet test RssReader.slnx

To test using Release configuration:

    dotnet test RssReader.slnx --configuration Release

The automated tests cover areas including:

- RSS and Atom parsing.
- Subscription management.
- SQLite persistence.
- Article identity and reading states.
- Feed retrieval and HTTP error handling.
- OPML import and export.
- Application ViewModel behavior.
- Asynchronous operation and regression scenarios.

Automated testing is supplemented by manual testing of the graphical interface, persistence, network failures, malformed feeds, and concurrent operations.

Passing the automated tests does not guarantee the absence of defects.

### Publishing for Windows

To generate a framework-dependent Windows x64 distribution:

    dotnet publish RssReader.App/RssReader.App.csproj --configuration Release --runtime win-x64 --self-contained false -p:PublishSingleFile=false -p:PublishTrimmed=false

The resulting application requires a compatible .NET 10 Runtime to be installed on the destination system.

Publishing the application generates its executable and supporting files. It does not necessarily incorporate all documentation, license texts, attribution notices, or other materials required for redistribution.

Anyone preparing a distribution should ensure that the applicable licensing and documentation requirements are satisfied.

Self-contained Windows builds have also been tested, but are not currently offered as official distributions pending further licensing review.

## Project Structure

The solution separates core application functionality, user interface behavior, and automated testing into several projects.

| Project | Purpose |
|---|---|
| `RssReader.Core` | Feed parsing, data models, application services, and persistence |
| `RssReader.App` | Avalonia desktop interface, views, and ViewModels |
| `RssReader.Console` | Console project used during development |
| `RssReader.Core.Tests` | Automated tests for core functionality and persistence |
| `RssReader.App.Tests` | Automated tests for application and ViewModel behavior |

The graphical application uses the Model-View-ViewModel (MVVM) pattern, supported by CommunityToolkit.Mvvm.

Core functionality is separated from the graphical interface to facilitate testing, maintainability, and potential reuse by future interfaces.

## Contributing

Contributions, feedback, bug reports, suggestions, and constructive criticism are welcome.

The project is still relatively young, and contributions need not be limited to source code.

Useful contributions may include:

- Reporting defects.
- Identifying problematic RSS or Atom feeds.
- Testing compatibility on different systems.
- Improving documentation.
- Suggesting interface and accessibility improvements.
- Contributing automated tests.
- Reviewing privacy, reliability, and data-preservation behavior.
- Proposing new capabilities or improvements to existing functionality.

### Reporting Bugs

When reporting a problem, please include relevant information where possible:

- The application version.
- Operating system and architecture.
- A description of the problem.
- Steps required to reproduce it.
- Expected behavior.
- Actual behavior.
- Relevant error messages.

Please review diagnostic output before sharing it. Feed URLs, file paths, request information, and other diagnostic details may contain information you do not wish to disclose publicly.

Do not submit private databases, authentication credentials, access tokens, or other sensitive information when reporting an issue.

### Contributing Code

Contributors are encouraged to:

- Keep changes focused and understandable.
- Preserve existing behavior unless a change is intentional.
- Consider the effects of failures and interrupted operations.
- Avoid unnecessary destructive operations.
- Add or update automated tests where appropriate.
- Run the existing test suite before submitting changes.
- Document significant changes to behavior.

Larger architectural changes or substantial new features are best discussed before extensive implementation.

### Help Name the Project

RSS Reader is currently operating under perhaps the most generic name imaginable for an RSS reader.

A more distinctive name will eventually be adopted, and suggestions are welcome.

Suggestions for names, logos, mottos, and other elements of the project's identity are appreciated. Appropriate credit will be given for contributions that are adopted.

Bonus points for anything related to lighthouses!

When the project is renamed, particular attention will be given to backward compatibility, including the preservation of existing subscriptions, archived articles, databases, and reading histories.

## License

Copyright © 2026 Greg Homan.

RSS Reader is licensed under the **GNU Affero General Public License, version 3 or later (AGPL-3.0-or-later)**.

This license permits users to run, study, modify, and redistribute the software, subject to its terms and conditions.

See `LICENSE` for the full license text and `ADDITIONAL-TERMS.md` for applicable additional terms.

Third-party components remain subject to their respective licenses.

---

RSS Reader is an ongoing effort to make independently distributed information easier to access, understand, organize, and preserve.
1
