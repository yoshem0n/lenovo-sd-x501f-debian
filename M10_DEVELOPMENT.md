# M10 development guidelines

These rules apply to M10-specific development in this fork.

- Use ThinkSmart View Debian as the upstream foundation. Prefer existing upstream implementations to unnecessary rewrites.
- Keep M10-specific boot, partition, device tree and hardware differences isolated. Do not assume TSV binaries or board configurations are compatible.
- Review shared kernel patches against the target kernel and configuration before applying them.
- Preserve upstream attribution, copyright and component-specific licenses.
- Keep credentials, private keys, personal configuration and proprietary firmware out of public commits.
- Do not change bootloader, boot images, partition layout or deploy to physical hardware without explicit approval.
- Reuse verified build assets; avoid unnecessary downloads and full copies.
- Record actual build and test results separately. Never mark unexecuted tests as passing.
- Continue independent build and verification steps where possible; document genuine blockers.
- Keep device-independent changes suitable for potential upstream contribution.
