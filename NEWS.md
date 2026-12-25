# NEWS

Mostly a historical list of [issues](https://github.com/teamsbc/distribution/issues) that have been done over time in TeamSBC. This gives a bit of an idea of the development and changes.

## 2026

### December

- **Automate Fedora rebuild updates.**
  Package CI checks daily for newer Fedora source RPMs and opens or
  refreshes one pull request per changed package. Pull request checks
  test the rebuilds on x86_64 and aarch64 without signing or publishing
  the resulting RPMs.

- **Simplify package repository URLs.**
  Package CI now publishes RPMs directly under
  `<branch>/<arch>/<repository>/`. Each branch tracks one Fedora major.
  We dropped dated snapshots, the `latest/` prefix, and per-build
  directories. The handbook explains how to coordinate package and image
  builds when a channel changes Fedora releases.

- **Rebuild Fedora packages with TeamSBC changes.**
  The new `rebuild` repository starts with `selinux-policy`. CI verifies
  pinned Fedora source RPMs, applies any local spec and source patches,
  and adds a `.teamsbc.N` release suffix. The first SELinux rebuild keeps
  Fedora's policy unchanged.

- **Allow systemd-networkd to use persistent storage under SELinux.**
  The TeamSBC policy now allows `networkctl` to connect to
  `systemd-networkd` and traverse `/var/lib/systemd` so it can pass the
  network storage directory to the service.
  [Fedora bug #2602601](https://bugzilla.redhat.com/show_bug.cgi?id=2602601)

- **Build Makalu unified kernel images in a separate pipeline.**
  Running `kernel-install` separately keeps UKI build tools such as
  `systemd-ukify` out of the shipped `/usr` partition. Makalu explicitly
  includes `systemd-udev` and `kmod` for device discovery and driver loading
  after leaving the initrd.

- **Include systemd-bless-boot in Makalu images.**
  Makalu now requests the separate `systemd-bless-boot` package so the
  system can mark a boot as successful.
  [#98](https://github.com/teamsbc/distribution/issues/98)

- **Match Makalu system extensions to the image they were built for.**
  Extension builds now record `IMAGE_ID` and `IMAGE_VERSION` so systemd
  can reject extensions built for a different image or version.
  [#43](https://github.com/teamsbc/distribution/issues/43)

- **Update U-Boot to 2027.01 RC4.**
  Dropped local Raspberry Pi 5 patches for NVMe and boot partition handling
  now covered upstream. The build also supports OpenSSL configurations
  without engines.

- **Fix SELinux labeling for systemd-networkd.**
  In systemd 263, `systemd-networkd` is a symlink to `networkctl`. TeamSBC
  now labels the shared binary so the service starts in its expected SELinux
  domain.

- **Move Makalu downloads and updates to branch-based URLs.**
  Image, update, and extension URLs now use `<branch>/<arch>/<image-id>/`.
  A transition update at the old URLs switches existing installations to the
  new update and extension feeds. The handbook and website use the new
  download paths. [#91](https://github.com/teamsbc/distribution/issues/91)

- **Reserve a unique image version for each build attempt.**
  Artifact CI targets one Fedora major version per branch and reserves a Git
  tag in the form `<branch>-<major>.<YYYYMMDD>.<serial>` before building. The
  serial allows multiple builds on the same UTC date without reusing a version.

- **Fix Makalu image builds after a Fedora systemd packaging change.**
  On x86_64 and aarch64, the unsigned systemd-boot package now supplies
  the EFI stub for `ukify` in the image and the bootloader for `bootctl`
  in the build root.

- **Add upstream support for matching extensions to a specific image.**
  systemd 263 can check `IMAGE_ID` and `IMAGE_VERSION` in extension metadata
  against the running system. Image-builder merged support for writing those
  optional fields. [#43](https://github.com/teamsbc/distribution/issues/43),
  [systemd #43339](https://github.com/systemd/systemd/pull/43339),
  [image-builder #2874](https://github.com/osbuild/image-builder/pull/2874)

### November

- **Add optional Makalu utility extensions.**
  Added `tar`, `rsync`, `zip`, `unzip`, `file`, `mtr`, `tree`, and `pv` as
  system extensions with disabled-by-default sysupdate features.

- **Prepare a Cockpit system extension.**
  Added a Cockpit extension build and a disabled-by-default sysupdate feature.
  The extension is not yet functional; PAM configuration and SELinux policy
  changes are still needed.

- **Allow systemd-homed to inspect shared-memory files under SELinux.**
  Extended the TeamSBC policy to allow file attribute checks needed during
  UID allocation, addressing denials seen when creating home directories.

- **Load system extensions earlier in boot** ([#90](https://github.com/teamsbc/distribution/issues/90)).
  Added the systemd-sysext dracut module to Makalu initrds so extensions can
  be merged before the main system starts.

- **Expand container and user documentation.**
  Added guidance for running Podman system services and using SSH keys with
  systemd-homed users, and documented SELinux policy reloads after updates.

- **Show readable file sizes in download indexes.**
  Updated the directory index generator and shared template to display file
  sizes with units.

- **Remove the TeamSBC repository configuration package.**
  Makalu images no longer pull in DNF repository definitions; package CI
  continues to publish the signing public key.

- **Drop the Lhotse variant** ([#88](https://github.com/teamsbc/distribution/issues/88)).
  Removed Lhotse from the image build matrix and its configuration packages,
  handbook, and website. Makalu is now the distribution's sole variant.

- **Match UKIs to their `/usr` partitions** ([#53](https://github.com/teamsbc/distribution/issues/53)).
  Added a version-specific `systemd.image_filter` kernel argument when building
  Makalu images, so each UKI selects the `/usr` partition from the same build.

- **Add more optional system extensions.**
  Added Podman, Valkey, and administration and debugging tools including
  jq, tcpdump, htop, iperf3, ethtool, smartmontools, nvme-cli, bind-utils,
  ripgrep, nmap, fio, i2c-tools, i2c-display, and bpftrace as extensions with
  disabled-by-default sysupdate features.

- **Retry artifact uploads** ([#86](https://github.com/teamsbc/distribution/issues/86)).
  Artifact, update, and extension uploads now retry failed copies up to three
  attempts, reducing build failures caused by transient upload errors.

- **Expand the handbook.**
  Added troubleshooting guidance and expanded the networking and user
  management instructions for Makalu.

- **Clean up unreferenced package repository files** ([#6](https://github.com/teamsbc/distribution/issues/6)).
  Package CI now removes RPMs and repository metadata no longer referenced by
  the published metadata, both from the latest repository and retained dated
  snapshots. Cleanup validates metadata and referenced objects before deletion.

- **Include Git in the package build container** ([#71](https://github.com/teamsbc/distribution/issues/71)).
  Added Git and zstd to the package CI container for source selection and
  repository metadata handling.

- **Fix activation of the lm-sensors system extension** ([#84](https://github.com/teamsbc/distribution/issues/84)).
  Renamed the Makalu extension and sysupdate feature from `lm_sensors` to
  `lm-sensors`. This avoids systemd interpreting the underscore as a version
  separator and keeps the extension image and release metadata names aligned.

### October

- **Add more optional Makalu system extensions.**
  Added image definitions and disabled-by-default sysupdate features for
  screen, WeeChat, pciutils, usbutils, lsof, strace, Mosquitto, copyparty,
  HAProxy, and lm-sensors, alongside the existing tmux extension.

- **Speed up system extension builds** ([#76](https://github.com/teamsbc/distribution/issues/76)).
  Contributed an image-builder change that builds extensions on the base tree
  and installs only the additional packages in a separate transaction. An
  example build with three extensions dropped from about seven to four minutes.

- **Restore Raspberry Pi 5 Ethernet** ([#81](https://github.com/teamsbc/distribution/issues/81)).
  Changed image builds to place the upstream kernel device trees for Pi 5
  Model B on the ESP, fixing the immediate Ethernet problem. Longer-term
  firmware and device-tree update handling remains under discussion in
  [#83](https://github.com/teamsbc/distribution/issues/83).

- **Fix Raspberry Pi 5 NVMe boot** ([#79](https://github.com/teamsbc/distribution/issues/79)).
  Added Raspberry Pi 5 U-Boot patches needed to boot from NVMe storage.

- **Expand Makalu maintenance instructions** ([#70](https://github.com/teamsbc/distribution/issues/70)).
  Documented automatic system updates and optional automatic reboots using
  the separate sysupdate timers. Expanded system extension instructions to
  distinguish enabled features, downloaded images, and active extensions,
  and added user management with `homectl`, including SSH login guidance.

- **Allow updates on removable boot media under SELinux** ([#78](https://github.com/teamsbc/distribution/issues/78)).
  Extended `teamsbc-selinux` to let `systemd-sysupdate`, `systemd-bless-boot`,
  and `systemd-pull` access removable block devices such as microSD cards.
  This allows partition updates and boot assessment on devices booting from
  removable media. Existing Makalu installations still need to reload the
  updated SELinux policy after an OS update.

- **Include nftables firewall tools by default.**
  Added `nftables` and `nftables-services` to the core image package set and
  documented nftables as the provided firewall tooling in the handbook.

- **Build system extensions for Makalu on Raspberry Pi 4 and 5.**
  Enabled the shared Makalu system extension definitions for `makalu-rpi4`
  and `makalu-rpi5`, building the tmux extension alongside those images as
  well as `makalu-virt`.

- **Complete the initial Makalu variant** ([#36](https://github.com/teamsbc/distribution/issues/36)).
  Reached the initial image-based system milestone: sysupdate delivers a
  versioned `/usr` partition and UKI, with matching system extensions built
  alongside the disk image from the same package inputs.

- **Rebuild CI containers daily** ([#58](https://github.com/teamsbc/distribution/issues/58)).
  Closed the CI container refresh task with daily scheduled builds of
  `ci-artifacts` and `ci-packages` for x86_64 and aarch64. Builds publish
  both rolling Fedora-version tags and dated tags.

- **Show source changes in artifact CI** ([#75](https://github.com/teamsbc/distribution/issues/75)).
  Added readable comparisons with the latest published build's sources to
  CI logs and job summaries, including package, checksum, and source option
  changes. Comparisons now run for manual and code-triggered builds as well
  as scheduled builds; only scheduled builds skip unchanged sources.

- **Fix signature verification dependencies** ([#54](https://github.com/teamsbc/distribution/issues/54)).
  Fixed Fedora's `systemd-container` packaging to require `gnupg2`, which
  `systemd-pull` needs to verify downloads. The upstream change was merged,
  preventing verification failures when no other package pulls in GnuPG.

- **Allow system extension downloads under SELinux.**
  Extended `teamsbc-selinux` to let `systemd-importd` download and manage
  extension images under `/var/lib/extensions`, including renaming completed
  downloads and removing partial or obsolete images.

- **Ship an optional tmux sysupdate feature** ([#69](https://github.com/teamsbc/distribution/issues/69)).
  Added a disabled-by-default feature and transfer to `teamsbc-config-makalu`
  for the `makalu-virt` tmux extension. The transfer uses the extensions
  publication domain and retains two versions under `/var/lib/extensions`.
  Named the build definition `tmux` and removed CI's `se-` prefix stripping.
  The internal release name now matches installation as
  `tmux_<version>.sysext.raw`, preserving strict filename checking without
  changes to image-builder. Published filenames remain unchanged.

- **Keep the latest three artifact, update, and extension builds** ([#55](https://github.com/teamsbc/distribution/issues/55)).
  Added version-aware cleanup across all three publication buckets, retaining
  three builds per branch, Fedora version, architecture, and image type.
  Older payloads, metadata, and checksum sidecars are removed together.
  Builds, cleanup, and index generation now run in one serialized pipeline,
  with signed checksum indexes regenerated after cleanup.

- **Update U-Boot and package firmware for Radxa Zero 3.**
  Updated `teamsbc-uboot` to the U-Boot 2026.10 stable release and added a
  `teamsbc-uboot-radxa-zero-3` subpackage for the RK3566-based board, including
  its Rockchip DDR initialization firmware.

- **Build Makalu for Raspberry Pi 5 and aarch64 virtual machines.**
  Added the `makalu-rpi5` image definition and enabled CI builds for it and
  aarch64 `makalu-virt`, including separate `/usr` and UKI update payloads.

- **Create the project website** ([#73](https://github.com/teamsbc/distribution/issues/73)).
  Built a VitePress website at `teamsbc.org` with downloads, project background,
  frequently asked questions, and sponsoring information. Added Czech, Dutch,
  French, German, Russian, and Spanish translations.

- **Migrate the handbook to VitePress** ([#72](https://github.com/teamsbc/distribution/issues/72)).
  Replaced mdBook with VitePress and separated maintenance instructions for
  Lhotse and Makalu. Added Makalu instructions for system updates with
  `updatectl` and for installing, removing, and listing system extensions.

- **Build system extensions alongside images** ([#38](https://github.com/teamsbc/distribution/issues/38)).
  Enabled experimental builds of a `tmux` system extension for `makalu-virt`,
  built alongside the image with matching `IMAGE_ID` and `IMAGE_VERSION`.
  CI publishes the EROFS extension, build metadata, and checksums to
  `extensions.teamsbc.net`.

- **Reduce the base image package set.**
  Moved `linux-firmware` and `fwupd-efi` into the hardware package set so
  virtual-machine images no longer include them by default. Excluded
  `parted`, `hostname`, and `openssh-clients` from the core package set, and
  `man-db` from Makalu.

- **Build artifacts daily when sources change** ([#20](https://github.com/teamsbc/distribution/issues/20), [#68](https://github.com/teamsbc/distribution/issues/68)).
  Artifact CI now runs daily and compares the new manifest's sources with
  the latest published build, skipping image builds and update publication
  when they match. Manual and code-triggered runs still rebuild unconditionally.
  Packages remain built on source changes rather than on a daily schedule.

- **Only rebuild changed packages** ([#67](https://github.com/teamsbc/distribution/issues/67)).
  Package CI records the source commit in repository metadata and rebuilds
  packages whose sources changed since that commit, retaining existing RPMs
  for unchanged packages. Shared build changes and manual runs rebuild all
  packages.

- **Export UKIs separately as part of an image build** ([#50](https://github.com/teamsbc/distribution/issues/50)).
  Makalu builds now export UKIs as separate files alongside the image,
  using the predictable entry names from #62. This lets CI publish UKIs
  to `updates.teamsbc.net` for sysupdate delivery, complementing the
  partition exports from #44.

### September

- **Reconcile Makalu partition sizes** ([#61](https://github.com/teamsbc/distribution/issues/61)).
  Makalu images now include two 2 GiB `/usr` partitions on both x86_64 and
  aarch64, matching the shipped `repart.d` configuration. The second slot is
  left empty for sysupdate and excluded from automatic mounting. This lets
  `systemd-repart` succeed without requiring a larger destination disk.

- **Configure predictable boot entry names** ([#62](https://github.com/teamsbc/distribution/issues/62), [#63](https://github.com/teamsbc/distribution/issues/63)).
  Configured `kernel-install` entry names to include the entry token, image ID,
  and architecture. Lhotse names include the kernel version to distinguish
  installed kernels; Makalu UKI names include the image version for updates.

- **Publish metadata alongside updates** ([#60](https://github.com/teamsbc/distribution/issues/60)).
  Makalu updates now include build metadata under `meta/<IMAGE_VERSION>/`,
  with checksum sidecars. Versioned paths preserve the manifests for each
  published update so users can inspect how it was built.

- **Clarify the offline provisioning workaround** ([#56](https://github.com/teamsbc/distribution/issues/56)).
  Updated the handbook to explain that the SELinux relabeling workaround is
  only needed when provisioning with host systemd tooling older than version
  262. Provisioning with systemd 262 or newer does not require the workaround.

- **Ship our own signing keys for sysupdate** ([#48](https://github.com/teamsbc/distribution/issues/48)).
  Moved the sysupdate signing keys out of `/etc` and into `/usr` by working with
  upstream Fedora to split the import keyring into a separate package, allowing
  us to ship our own keys cleanly without blocking `/etc` immutability.

- **Create a `teamsbc-uboot` package** ([#47](https://github.com/teamsbc/distribution/issues/47)).
  Built a custom `teamsbc-uboot` package with per-board subpackages for images.
  This avoids the disk space overhead of shipping all U-Boot images in `/usr`
  and lays the groundwork for TPM2 support ahead of Fedora.

- **Write `IMAGE_ID` and `IMAGE_VERSION` into `os-release` at build time** ([#41](https://github.com/teamsbc/distribution/issues/41)).
  `image-builder` now passes `IMAGE_ID` and `IMAGE_VERSION` through to the RPM
  stage so images and their sysexts can be versioned at build time, making them
  compatible with `systemd-sysupdate`.

- **Label partitions with `IMAGE_VERSION`** ([#49](https://github.com/teamsbc/distribution/issues/49)).
  The `/usr` partition is now labeled with the `IMAGE_VERSION` it was built
  with so that `systemd-sysupdate` can discover and update it.

- **Offline provisioning with `systemd-firstboot` leads to non-functioning system** ([#29](https://github.com/teamsbc/distribution/issues/29)).
  Fixed a bug where using `systemd-firstboot --image` for offline provisioning
  of root password and timezone caused services to fail on boot, leaving the
  system unusable.

- **Only build `rawhide`** ([#51](https://github.com/teamsbc/distribution/issues/51)).
  Narrowed CI to only build rawhide, since the project relies heavily on recent
  upstream releases.

- **Export partitions separately as part of an image build** ([#44](https://github.com/teamsbc/distribution/issues/44)).
  Added support in `image-builder` to export individual partitions (like `/usr`)
  as separate files during the build, enabling sysupdate-compatible update
  delivery.

- **Update `updates.teamsbc.net` through CI** ([#45](https://github.com/teamsbc/distribution/issues/45)).
  CI now automatically publishes built artifacts to `updates.teamsbc.net`,
  closing the loop on the automated update pipeline.

### August

- **Rename `standard` to `lhotse`** ([#37](https://github.com/teamsbc/distribution/issues/37), [#33](https://github.com/teamsbc/distribution/issues/33)).
  Adopted abstract naming for variants (Himalayan mountains) instead of names
  that imply a value judgement. The `standard` variant is now called `lhotse`.

- **Sign RPMs** ([#4](https://github.com/teamsbc/distribution/issues/4)).
  RPMs in our repositories are now signed and the public keys are included in
  the repos package.

- **Dracut does not allow for `root=dissect`** ([#35](https://github.com/teamsbc/distribution/issues/35)).
  Submitted an upstream fix to dracut to accept all `root=` values that systemd
  supports, not just `gpt-auto`. Needed for the Makalu image-based variant.

- **Correctly handle cmdline in `60-ukify`** ([#40](https://github.com/teamsbc/distribution/issues/40)).
  Fixed an upstream systemd issue where the `60-ukify` kernel-install plugin
  didn't detect running in a container, resulting in the wrong command line
  being embedded in the UKI.

- **No non-default tooling for kernel filename** ([#39](https://github.com/teamsbc/distribution/issues/39)).
  Adjusted `kernel-install` upstream to support configurable entry names so
  UKIs can be named with a `VERSION_ID` for sysupdate compatibility.

- **Create sysupdate update infrastructure** ([#42](https://github.com/teamsbc/distribution/issues/42)).
  Set up a dedicated subdomain to serve systemd-sysupdate updates including
  split-out `/usr` partitions, UKIs, and sysexts.

- **Support Fedora 46** ([#46](https://github.com/teamsbc/distribution/issues/46)).
  Added Fedora 46 support after the Fedora branch point and dropped Fedora 44.

### July

- **`systemd-repart` fails to start on build** ([#31](https://github.com/teamsbc/distribution/issues/31)).
  Fixed a disk image alignment mismatch between `image-builder` and
  `systemd-repart` that caused repart to fail when the image wasn't resized
  after building. Addressed upstream and enabled the fix.

### June

- **Use `systemd-boot`** ([#9](https://github.com/teamsbc/distribution/issues/9)).
  Switched from `grub2` to `systemd-boot` as the bootloader, requiring
  upstream work in `image-builder` to support the U-Boot to EFI to
  systemd-boot transition.

- **Identical BLS entry titles for different kernels** ([#23](https://github.com/teamsbc/distribution/issues/23)).
  Fixed an issue where multiple installed kernels produced identical BLS entry
  titles, making it hard to tell them apart.

- **Raspberry Pi 4 does not boot** ([#25](https://github.com/teamsbc/distribution/issues/25)).
  Fixed a boot regression on Raspberry Pi 4 caused by the BLS prefix not being
  adjusted properly after the `systemd-boot` changes. Required an upstream
  `image-builder` fix.

- **Copy firmware from build tree** ([#8](https://github.com/teamsbc/distribution/issues/8)).
  Changed to install `uboot-images-armv8` in the build tree and copy from there
  instead of installing it into the system tree, saving significant disk space.

- **Create a `teamsbc-selinux-policies` package** ([#28](https://github.com/teamsbc/distribution/issues/28)).
  Created a package to ship temporary SELinux policies for components that don't
  have correct policies yet in Fedora, avoiding the need to patch and maintain
  each affected package downstream.

- **Enable boot counting** ([#27](https://github.com/teamsbc/distribution/issues/27)).
  Enabled `systemd-boot` automatic boot assessment by shipping an
  `/etc/kernel/tries` file in the release package.

- **Include `wpa_supplicant` in standard build** ([#26](https://github.com/teamsbc/distribution/issues/26)).
  Added `wpa_supplicant` to images for devices with wifi controllers, needed by
  `systemd-networkd` for WLAN credential configuration.

- **Provide `standard-rpi5` artifacts** ([#30](https://github.com/teamsbc/distribution/issues/30)).
  Added Raspberry Pi 5 as a supported board now that upstream support is
  sufficiently mature.

### May

- **Implement dated repositories** ([#15](https://github.com/teamsbc/distribution/issues/15)).
  Implemented dated builds for packages (matching what was already done for
  artifacts), including a cleanup workflow for old builds.

- **Consider dropping `legacy` variant** ([#21](https://github.com/teamsbc/distribution/issues/21)).
  Dropped the `legacy` variant, which targeted boards without GPT table support
  and differed significantly from the standard variant.

- **Create a `teamsbc-config-*` package** ([#7](https://github.com/teamsbc/distribution/issues/7)).
  Created a config package containing `systemd-repart` files and other default
  service configurations for GPT-based image types.

- **Omit `root=` kernel argument configuration** ([#22](https://github.com/teamsbc/distribution/issues/22)).
  Stopped writing the `root=` kernel argument so that
  `systemd-gpt-auto-generator` mounts the root partition instead, which
  correctly honors the growfs flag. Required upstream `image-builder` work.

### April

- **Generate HTML indexes** ([#5](https://github.com/teamsbc/distribution/issues/5)).
  Added HTML directory listing generation for artifact and package repositories
  hosted on Cloudflare R2, generated as part of the GitHub Actions workflows.

- **Use `systemd-gpt-auto-generator` where available** ([#2](https://github.com/teamsbc/distribution/issues/2)).
  Switched GPT-based image types from explicit systemd mount units to
  `systemd-gpt-auto-generator` for automatic partition discovery during boot.
  Required upstream `image-builder` work.

- **Don't write `hostname`** ([#18](https://github.com/teamsbc/distribution/issues/18)).
  Stopped manually writing the hostname in image definitions since
  `teamsbc-release` already provides the default hostname via systemd first
  boot.

- **Don't write `/etc/sysconfig/kernel`** ([#17](https://github.com/teamsbc/distribution/issues/17)).
  Stopped writing kernel sysconfig values in image definitions since `grubby`
  now owns the file and writes the appropriate defaults itself.

- **Move `.osbuild-manifest.json` into `meta/` subdirectory** ([#16](https://github.com/teamsbc/distribution/issues/16)).
  Moved osbuild JSON manifests from alongside images into a `meta/`
  subdirectory to reduce clutter in directory listings.

- **Share the index template for artifacts and packages** ([#19](https://github.com/teamsbc/distribution/issues/19)).
  Extracted the duplicated `s3-directory-listing` template into its own
  repository and submoduled it into both artifacts and packages.

### March

- **Figure out if `systemd-timesyncd` is set up correctly** ([#12](https://github.com/teamsbc/distribution/issues/12)).
  Verified that `systemd-timesyncd` works correctly out of the box in the
  artifacts.

- **Drop `sudo` from artifacts** ([#13](https://github.com/teamsbc/distribution/issues/13)).
  Removed `sudo` from the artifacts in favor of the systemd-provided `run0` for
  privilege escalation.

- **Set up CI for the handbook** ([#14](https://github.com/teamsbc/distribution/issues/14)).
  Set up automatic building and deployment of the `mdbook`-based handbook at
  `handbook.teamsbc.org`.

### February

- **`systemd-homed` is broken** ([#1](https://github.com/teamsbc/distribution/issues/1)).
  Fixed a bug where creating a user through the `systemd-homed` first boot
  wizard resulted in a login failure due to `authselect` not being configured to
  unlock the home directory.

- **Split apart `standard` into `standard` and `legacy`** ([#3](https://github.com/teamsbc/distribution/issues/3)).
  Introduced a `legacy` variant for older boards that only support MBR partition
  tables, separate from the GPT-based `standard` variant.
