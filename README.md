# EduClassroomControl downloads

This public repository is the binary-only download channel for EduClassroomControl. Application source is kept private and is not included here.

## Release status

There is no Edu-branded release yet. The existing prereleases `v0.2.0` and `v0.1.0` predate the Edu naming requirement and contain installers named `Classroom-Control-...`. They remain historical prereleases and are not presented as compliant Edu releases.

Do not publish a new release until the application license and third-party notices are confirmed and the Thai/Sarabun runtime checks pass for the web and installed editions. Future installers and public-facing names must start with `Edu`.

## Current prerelease scope

The historical Windows x64 prereleases include a Teacher Setup and a Student Agent Setup. The teacher app hosts a direct WSS/TLS connection on TCP 8443; the student agent connects through an authorized LAN or routed VPN. There is no relay service.

After first setup, the agent stores connection settings in Local AppData and protects the room code with Windows DPAPI. It starts with Windows, appears in the system tray, and retries after a network interruption. A teacher must approve an agent each time it joins a room.

The teacher can message selected computers, request a Windows lock after confirmation, and request one still image. The student agent asks the student to approve each image request. Images are limited to 320×180; there is no continuous recording, streaming, or mouse/keyboard control.

The prereleases do not include separate teacher accounts or developer signatures. The WSS/TLS connection runs directly between the agent and teacher computer; there is no relay. Testing on a separate student computer over LAN has not been recorded. Future binary releases must include the required license, `NOTICE`, `ATTRIBUTION.md`, font license notices, checksums, and a signature when available.

This repository will not contain application source code or source archives.
