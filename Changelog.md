# Changelog

## Unreleased

- `build-image.sh` downloads and verifies the tarball once into `cache/`
  for all platforms, it is unpacked in a separate build stage;
  `curl` is no longer in the image
- `update-dockerfile.py` also upgrades the locked Python dependencies; `--keep-dependencies` skips that

## Version 2.29.0-1 (2026-12-20)

- Upgrade to Alpine 3.25

## Version 2.29.0 (2026-11-23)

- Upgrade to MantisBT v2.29.0

## Version 2.28.4-3 (2026-11-20)

- Switch to Alpine with prebuilt PHP 8.5 packages instead of the official
  `php` image: no compilation, smaller image, faster cross builds
- `www-data` keeps uid/gid 33, existing volumes keep working
- `build-image.sh [TAG]`: tag with `TAG` only instead of version and `latest`
- `update-dockerfile.py` updates Alpine and PHP packages,
  `--keep-php-version` is now `--keep-base-version`
- `build-image.sh` tags `localhost/xlrl/mantisbt`
- Add `VERSION` file, written by `update-dockerfile.py` and read by `build-image.sh`
- Reduce setup check warnings (#10): disable `register_argc_argv`, enable
  `log_errors`, remove the unneeded `doc` folder
- Raise default `PHP_MAX_UPLOAD_SIZE` to 5M to match the mantis default
- Hide PHP and Apache version information
- Document `$g_path` and reverse proxy setups with a base path (#10)

## Version 2.28.4-2 (2026-10-22)

- Upgrade to PHP 8.5.12, fixes CVE-2026-109618 and CVE-2026-109619 (#37)
- Add `build-image.sh` to build a multi-arch image (amd64, arm64) with podman
- Add `.dockerignore` to keep runtime data out of the build context
- Add this changelog
- Add badges to the README, version badges are updated by `update-dockerfile.py`
- Get latest PHP image tag from the official-images manifest
- Compile PHP extensions in parallel to speed up (cross) builds

## Version 2.28.4-1 (2026-08-25)

- Fix SHA512 for MantisBT
- Document how to fix ownership of `config` and `custom`

## Version 2.28.4 (2026-07-01)

- Upgrade to MantisBT v2.28.4
- Upgrade to PHP 8.5.7

## Version 2.28.3 (2026-05-14)

- Upgrade to MantisBT v2.28.3

## Version 2.28.2 (2026-05-10)

- Upgrade to MantisBT v2.28.2
- Upgrade to PHP 8.5.6

## Version 2.28.1 (2026-03-16)

- Upgrade to MantisBT v2.28.1
- Upgrade to PHP 8.5.4
- Fix docker warnings for ENV directives

## Version 2.28.0 (2025-12-30)

- Upgrade to MantisBT v2.28.0
- Upgrade to PHP 8.5.1
