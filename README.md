# Smart-Home Web Application

[English](README.md) | [中文](README.zh-CN.md)

## Project Overview

This repository contains the public static web build of Smart-Home, a browser client for authenticated home, device, scene, alert, and account management. The data screen is intentionally published as a separate repository: [Smart-Home-DataScreen](https://github.com/XXXXXQ-0206/Smart-Home-DataScreen).

The repository contains the deployable frontend bundle, not the original private development workspace. It does not include backend services, databases, user data, or credentials.

## Features

- Browser-based Smart-Home authentication and house selection.
- Device, scene, environment, alert, guest, and profile views.
- API requests sent to the configured Smart-Home backend.
- Static hosting compatible with Nginx, object storage, and GitHub Pages-style deployments.

## Screenshots

The repository includes the UI assets used by the web build. No user or household screenshots are included.

## Installation

No package installation is required for the published bundle. Copy `index.html` and `assets/` to a static web server.

For local inspection:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/`.

## Usage

The frontend uses relative `/api` paths by default. Configure an HTTPS reverse proxy so `/api` reaches the Smart-Home backend, or rebuild the frontend from the private source workspace with the backend base URL required by your deployment. Never edit a production token into a static asset.

The weather view contains the non-secret placeholder `__AMAP_WEB_SERVICE_KEY__`; configure a valid provider key through your controlled build or service configuration if that optional view is enabled.

## Build Instructions

The original source build is maintained outside this public static-bundle repository. For a reproducible deployment, serve the committed bundle and verify that the backend, CORS policy, HTTPS certificate, and authentication flow are configured before exposing it to users.

## Project Structure

```text
index.html       Static application entry point
assets/          Bundled JavaScript, CSS, and UI images
.github/         Security automation and dependency update configuration
```

## Roadmap

- Publish a clean-room source distribution when the source workspace is ready for public release.
- Add a documented reverse-proxy example for the Smart-Home API.
- Add a deployment smoke test for the login and API bootstrap route.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md). Changes to generated assets should include the source build context and a verification receipt.

## License

Released under the [MIT License](LICENSE), subject to the third-party notices of bundled dependencies.

## FAQ

### Does this repository include the backend?

No. A compatible Smart-Home API service is required.

### Does it include the data screen?

No. The live API data screen is maintained separately in [Smart-Home-DataScreen](https://github.com/XXXXXQ-0206/Smart-Home-DataScreen).

## Acknowledgements

The bundle uses Vue, uni-app runtime components, UView components, and other open-source packages. Their licenses remain applicable to the distributed bundle.

## Disclaimer

This software is provided **AS IS**, without warranty of any kind. The author and contributors are not liable for any direct, indirect, incidental, special, consequential, or other damages arising from its use. You use it at your own risk and are responsible for backend authorization, data protection, deployment security, and operational safety. Do not use it for unlawful activity, unauthorized access, unsafe automation, or any deployment where a malfunction could cause injury, property damage, or loss of access to a home.
