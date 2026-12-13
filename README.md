# Lenovo Smart Display M10 Debian

Development port of lightweight Debian 13 ARM64 for the Lenovo Smart Display M10 (SD-X501F), based on [ThinkSmart View Debian](https://github.com/m0s4ik/thinksmart-view-debian).

> **Development status:** Work in progress. The M10 integration is not yet fully validated. Do not flash the existing ThinkSmart View images or follow its device-specific installation instructions on the M10.

## Development direction

- Follow ThinkSmart View Debian upstream wherever compatible, including its build system, packages, libraries and system services.
- Reuse shared kernel fixes and drivers after compatibility review.
- Preserve M10-specific boot architecture, partition layout, device tree and hardware configuration.
- Keep device-specific differences small and maintainable.
- Validate changes on the M10 before declaring support.
- Consider contributing device-independent improvements upstream.

## Related projects

- [Upstream: ThinkSmart View Debian](https://github.com/m0s4ik/thinksmart-view-debian)
- [M10 hardware research and validation](https://github.com/yoshem0n/lenovo-sd-x501f-research)

## Credits and licensing

This fork builds on Andrea Mattera (m0s4ik)'s ThinkSmart View Debian project and its contributors. See the [original README and credits](https://github.com/m0s4ik/thinksmart-view-debian/blob/main/README.md).

Existing copyright notices and component-specific licenses remain applicable. See [LICENSE](LICENSE) and the individual source files. This project is not affiliated with or endorsed by Lenovo.
