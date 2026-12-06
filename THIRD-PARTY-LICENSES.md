# Third-Party Licenses and Institutional Licensing Policy

## 1. Institutional licensing policy

The SIS-INF organization uses open-source licenses according to the nature and requirements of each project.

### MIT as the default license

MIT is the default license for institutional projects developed by SIS-INF.

It permits users to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided that the copyright notice and permission notice are included.

The repository includes the MIT license text in [`LICENSE`](LICENSE).

Official text: https://opensource.org/license/mit

### GPL-3.0 for Moodle ecosystem components

Some projects require a different license because of their integration with an existing ecosystem and its licensing requirements.

For example, **ChuspaSocial** is a Moodle plugin distributed under GPL-3.0. Its licensing follows the requirements applicable to Moodle plugins and the GPL ecosystem.

GPL-3.0 grants users the freedoms to use, study, modify, and redistribute the software under the terms of the license, including its conditions for distributing modified versions.

Official text: https://www.gnu.org/licenses/gpl-3.0.html

### Project license overview

| Project | License |
| --- | --- |
| ChuspaDB | MIT |
| ChuspaNumeric | MIT |
| ChuspaPulse | MIT |
| ChuspaSocial | GPL-3.0 |
| ChuspaCalc | MIT |
| ChuspaOlimpiada | MIT |

The license of each project must be checked in its own repository before redistribution or reuse.

## 2. Python dependencies

The institutional profile scripts use Python.

The current `pyproject.toml` contains pytest configuration but does not declare runtime dependencies.

### Runtime dependencies

The profile scripts use Python's standard library. In particular, the GitHub API client uses `urllib` for HTTP requests and does not require the third-party `requests` package.

- `urllib`: standard-library module used for HTTP communication.
- `requests`: not currently declared or used as a project dependency.

### Development and testing dependency

- **pytest:** used to execute the project's automated tests. It is installed in the Python testing workflow and is a development dependency, not a runtime dependency.

Installation:

```bash
python -m pip install pytest
```

Run tests:

```bash
pytest -q
```

## 3. External services and resources

The README files use external services and resources to display institutional information.

### Shields.io

Service: https://shields.io/

Used to generate badges showing project statistics and programming-language percentages in `README.md` and `README.en.md`.

The badges are external images. Their availability and appearance depend on the Shields.io service.

### GitHub-hosted images and avatars

The README files use resources hosted by GitHub:

- Institutional banners hosted in the repository's `assets/` directory and served through `raw.githubusercontent.com`.
- Contributor avatars served from `github.com`.
- Project and contributor links pointing to GitHub repositories and profiles.

These resources should retain their original attribution and destination links when reused.

### Institutional website and social media

The README files link to the official institutional website:

https://www.sisinf.fni.uto.edu.bo/

They also link to the official Facebook page:

https://www.facebook.com/FNI.SisInf/

These are external destinations, not software dependencies.

### Icons and symbols

The README files use Unicode symbols and emoji for visual identification of sections and information. These are text characters and do not require an external icon library.

## 4. Attribution and reuse guidelines

When using third-party resources in SIS-INF documentation and projects:

- Preserve applicable copyright and license notices.
- Include attribution when required by the resource's license or terms.
- Keep links to official sources and services.
- Verify the license of each dependency before adding or redistributing it.
- Do not assume that all projects share the same license; check the individual repository.

## 5. Official license references

- [MIT License](https://opensource.org/license/mit)
- [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html)
- [Moodle licensing information](https://moodledev.io/general/community/communication)

---

This document describes the licensing policy and external resources identified in the SIS-INF repositories and README files. Project-specific license files take precedence for the terms applicable to each project.
