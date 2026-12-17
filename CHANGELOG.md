# Changelog

## [v0.4.1](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.4.1) - 2026-12-17

### Removed
- Remove the retired enable_safety_checker option from the embedded MCP contract.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [v0.4.0](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.4.0) - 2026-11-30

### Added
- Support the three public Seedream 5.5 model IDs, output resolution and background controls, and layer decomposition image limits and text recognition.

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.


## [v0.3.1](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.3.1) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.3.0](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.3.0) - 2026-10-15

### Added
- The Seedream edit-image tool accepts an optional background of transparent for seedream-5-pro-edit only; it requires exactly one PNG source image with an alpha channel and output_format png. Other Seedream edit models reject background.

### Changed
- Declare the 1:1 server default for aspect_ratio and the 2k server default for output_resolution on seedream-v4-text-to-image and seedream-v4-edit.
- Seedream 5 Lite prompts accept 4-2995 characters, Seedream 5 Pro prompts need at least 4 characters, and Seedream v4 seed is at most 1000000.
- Non-Pro Seedream edit models no longer disclose background. Seedream 5 Pro edit continues to disclose only transparent.


## [v0.2.0](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.2.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.
- Document the output_count default of 1 on text_to_image and edit_image.
- Depend on @runapi.ai/mcp-core 0.4.5 and send task creation and lookup to each tool's published route.


## [v0.1.9](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.9) - 2026-08-12

### Added
- Add the layer decomposition tool and model contract to the Seedream MCP server.


## [v0.1.8](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.8) - 2026-07-31

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.1.7](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.7) - 2026-07-20

### Added
- Add Seedream 5-Lite `output_format` support with `png` and `jpeg` validation.
- Add Seedream 5 Pro text-to-image and edit-image tools with their input contracts.

### Fixed
- Validate model-specific source image minimum and maximum counts from the generated contract.


## [v0.1.6](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.6) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.5](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.5) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.4](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Publish MCP server v0.1.4.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.3](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Seedream MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.2](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.2) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.1](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.1) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Seedream so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.0](https://github.com/runapi-ai/seedream-mcp/releases/tag/v0.1.0) - 2026-06-23

### Added
- Initial release of the Seedream MCP server: create tasks, poll their status, and check pricing for every Seedream model with a single RunAPI API key.
