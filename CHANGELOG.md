# Changelog

## [0.1.2](https://github.com/jpe-cribl/cc-edge-macos-process-telemetry-io/compare/v0.1.1...v0.1.2) (2027-01-01)


### Bug Fixes

* **ci:** follow Cribl v0 and provide a default pack route ([054d582](https://github.com/jpe-cribl/cc-edge-macos-process-telemetry-io/commit/054d5822565128c874c98cc871556a342831b28b))
* **pipeline:** send only the documented fields ([#49](https://github.com/jpe-cribl/cc-edge-macos-process-telemetry-io/issues/49)) ([e9be091](https://github.com/jpe-cribl/cc-edge-macos-process-telemetry-io/commit/e9be09153b4658e32c4c8e9fc5511b9ffd7b812e))

## 0.1.0

- Adds the `macos_process_lifecycle` pipeline. It parses macOS Endpoint
  Security process lifecycle events (exec, fork, exit) into top-level
  fields, including the fork child's `child_pid` and `child_exe`, sets
  `index` to `os` and `sourcetype` to `macos:process:lifecycle`, removes the
  parsed Endpoint Security objects, and drops events with no exec, fork or
  exit record.
