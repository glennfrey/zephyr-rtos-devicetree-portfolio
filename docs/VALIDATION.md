# Validation Record

## Source provenance checks

- The upstream repository was cloned from <https://github.com/niekiran/mastering-zephyr>.
- The baseline was fixed at commit `591e398b90159d6d0aa50d24d84aff6b7c4612a8`.
- The portfolio technical source was extracted using `git archive`, excluding upstream Git metadata.
- The upstream Apache-2.0 `LICENSE` was retained.
- The upstream root README was preserved as `docs/UPSTREAM_README.md`.
- A text-file credential-pattern scan found no obvious embedded passwords, API keys, access keys, or private-key blocks. The only token-related match was the GitHub Actions `id-token: write` permission used for documentation deployment, not a stored credential.

## Portfolio cleanup checks

- Application, driver, board, Devicetree, build, library, and test source files were intended to remain byte-identical to upstream.
- The local settings file `003_za_tilt_brick_breaker/.claude/settings.local.json` was excluded because it contained machine-specific paths.
- The root README was deliberately replaced; its original content was preserved under `docs/`.
- Additional Markdown documentation and `NOTICE` were added.

The final archive verification compares every retained upstream file other than the intentionally replaced README and excluded local settings file against the upstream Git commit.

## Not performed

- No Zephyr SDK or toolchain installation.
- No `west update`, application build, or firmware linking.
- No Twister or Ztest execution.
- No GitHub Actions run on the personalized package.
- No board flashing or hardware-in-the-loop testing.
- No verification of the FastBit STM32 Nano, MPU6050, display, buttons, or LEDs.
- No confirmation of personal modifications made during the course.

## Release implications

This is a properly attributed, course-based personal portfolio built on an upstream Zephyr baseline. It should not yet be described as a fully rebuilt or hardware-validated project collection. Add build logs, test output, personal commits, and hardware evidence as those results are actually produced.
