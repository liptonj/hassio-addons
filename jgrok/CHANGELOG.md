# Changelog

## 2026.12.5

- Bundle the signed JGROK 2026.12.5 Linux agent (lockstep YEAR.MONTH.COUNT versioning).
- Adds native channel streams, QUIC/HTTP/2 carriers with WSS fallback, and HTTPS local services.

## 0.3.46

- Publish Supervisor images as `ghcr.io/liptonj/jgrok-{arch}:0.3.46`.
- Bundle the signed JGROK 0.3.45 Linux agent (tunnel mux HTTP splice).


## 0.3.45

- Bundle the signed JGROK 0.3.45 Linux agent.
- Stream local-network HTTP over TCP / tunnel mux so Supervisor logs and
  VS Code workbench assets are no longer buffered as a single JSON body.


## 0.3.41

- Bundle the signed JGROK 0.3.41 Linux agent.
- Keep the add-on session alive when WebSocket TCP splice data arrives before
  the local Home Assistant connection is open.

## 0.3.40

- Bundle the signed JGROK 0.3.40 Linux agent.
- Restore the public Host and trusted `X-Forwarded-*` headers on local HTTP
  forwards so Home Assistant login and WebSocket upgrades work through hostname
  tunnels.
- Log the running agent version when the add-on starts.

## 0.3.23

- Remove relay/control-plane selection from user configuration.
- Use the JGROK-managed production control address for device registration;
  the control plane assigns the appropriate relay.
- Continue bundling the signed JGROK 0.3.22 agent release.

## 0.3.22

- Update the bundled JGROK agent to the signed 0.3.22 release.

## 0.3.20

- Initial Home Assistant add-on for the signed JGROK 0.3.20 agent release.
- Added browser-code registration from the add-on log.
- Persisted the private device credential and installation identity under
  `/data/jgrok`.
- Added automatic re-registration for missing, invalid, or expired
  credentials.
- Published `amd64` and `aarch64` images to Docker Hub with a
  multi-architecture manifest.
