![](/assets/3c34d4d23d484c3b.png)
  
# MagicNet

  After installing the module, add one subscription URL to get started.

[![](/assets/e9839933b407dfbb.svg)](https://github.com/LIghtJUNction/MagicNet/releases/tag/v1.9.12)
[![](/assets/c413897f074c8308.svg)](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/BUILD_PROMPT.md)
[![](/assets/47d376a103861b54.svg)](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/LICENSE)

[简体中文](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/README.zh-CN.md) · [English](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/README.en.md) · [Русский](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/README.ru.md) · [Download](https://github.com/LIghtJUNction/MagicNet/releases) · [Evidence](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/VERIFICATION.md)

MagicNet uses its own configuration by default. For advanced setups, you can choose a provider’s complete sing-box configuration and apply [configuration overrides](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/config-overrides.md).

## Install on your phone

[![](/assets/d6e1d5d738db2120.gif)](https://github.com/LIghtJUNction/MagicNet/releases/latest)

**For rooted Android arm64 phones with Magisk, KernelSU or APatch.** Open [the latest software release](https://github.com/LIghtJUNction/MagicNet/releases/latest) and choose your package.

Download
Use it when

`MagicNet.zip`
The phone can download components during installation

`MagicNet-full.zip`
You need the components bundled for offline installation

Install the ZIP in your root manager, restart, and open the module WebUI. Turn off Android **Private DNS** so DNS follows the module's configured path.

## Bring your own subscription

[![](/assets/7a886259d495c21f.gif)](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#url-%E4%B8%8E%E6%9C%AC%E5%9C%B0%E8%AE%A2%E9%98%85)

Open **Subscriptions**, paste your public HTTPS subscription URL and choose **Add and enable**. MagicNet prepares and validates the configuration before applying it. Local file imports are also available. If validation fails, the previous working configuration stays in place. Subscriptions and nodes are supplied by you.

[URL and file imports](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#url-%E4%B8%8E%E6%9C%AC%E5%9C%B0%E8%AE%A2%E9%98%85) · [First-use guide](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#%E7%AC%AC%E4%B8%80%E6%AC%A1%E4%BD%BF%E7%94%A8%E8%B7%9F%E7%9D%80%E6%96%B0%E6%89%8B%E5%BC%95%E5%AF%BC%E5%AE%8C%E6%88%90)

## Optional: per-app routing

[![](/assets/68b59ca15a01a9ae.gif)](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#%E5%BA%94%E7%94%A8%E7%AD%96%E7%95%A5)

For per-app adjustments, open **Apps** and choose a policy. The animation shows one browser changing its route.

Policy
What happens

**Proxy**
MagicNet sends the app through the proxy

**Direct**
MagicNet handles the app and uses a direct outbound connection

**Bypass**
The app skips MagicNet's traffic and DNS capture

You can also set [Wi-Fi rules](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#wi-fi-ssidbssid-%E7%AD%96%E7%95%A5) and choose the route for devices on an [existing hotspot](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#%E7%83%AD%E7%82%B9).

## Optional: nodes and connection checks

[![](/assets/942ff744ae1bb6d7.gif)](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md#%E8%8A%82%E7%82%B9%E6%B5%8B%E8%AF%95%E4%B8%8E%E8%87%AA%E5%8A%A8%E7%BB%84)

Use **Nodes** when you want to test latency, select a node or choose an automatic group. Then check **Overview** and **Diagnostics**. The default is **TUN**. Advanced eBPF mode depends on the device's kernel.

These loops illustrate the controls and routing choices. [Open the full user guide](https://github.com/LIghtJUNction/magicnet-android/blob/main/docs/user-guide.md) for configuration and troubleshooting, or [report a problem](https://github.com/LIghtJUNction/MagicNet/issues).

## One link. That is all.

[![](/assets/f9c21b143025d705.gif)](https://github.com/LIghtJUNction/MagicNet/releases/download/promo-2026-12-11-one-link-v1/magicnet-one-link.mp4)

An illustration of the default setup after module installation: one subscription URL, **Add and enable**, then automatic configuration. The example URL and timing are illustrative.

[Download the film · 14 s, silent MP4](https://github.com/LIghtJUNction/MagicNet/releases/download/promo-2026-12-11-one-link-v1/magicnet-one-link.mp4) · [Animation source](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/docs/promo/one-link/)

For AI agents and developers · source, builds and verification
MagicNet manages subscriptions, app/domain/Wi-Fi/hotspot routing, DNS, selectors and Tailscale through a multilingual web console and CLI. It supports explicit `tun|ebpf` modes, defaults to TUN, and packages a sing-box-compatible runtime for Android root/arm64 with Magisk, KernelSU or APatch.

## Start here

Goal
Entry point

Install and use MagicNet
[Releases](https://github.com/LIghtJUNction/MagicNet/releases) and [v1.9.12 installation notes](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/docs/releases/v1.9.12.md)

Build the maintained implementation
[Source repository](https://github.com/LIghtJUNction/magicnet-android) and [build guide](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/generated/magicnet-android/docs/build.md)

Rebuild from requirements
[Product recipe](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/BUILD_PROMPT.md) and [acceptance](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/ACCEPTANCE.md)

Publish a version
[Release guide](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/docs/releasing.md)

## Current state

Layer
Current state

Published Android package
[`v1.9.12 / 10630`](https://github.com/LIghtJUNction/MagicNet/releases/tag/v1.9.12)

Recipe
`0.3.54`

Fixed implementation commit
`4e24f86e2c3678639c5b85a5ce10e61e8e52cf4a`

Fixed sing-box core
`3a155d21872b22e6b9b75326c98d11f7ff159a2e` / `1.15.0-alpha.13`

The recipe defines required behavior; the pinned source provides the maintained implementation; Releases provide installable artifacts. [Verification](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/VERIFICATION.md) records source tests, package checks, Android emulator results and physical-device observations separately.

A locally built `v1.9.1 / 10619` candidate from source [`5169e071`](https://github.com/LIghtJUNction/magicnet-android/commit/5169e07155a47d16f3c5e610a8aa368cc2d08b02) has been checked on one ARM64 phone: upgrade with configuration retention, HTTPS from an ordinary app UID with a real subscription, navigation across 14 pages, a physical tap opening Zashboard with local node data, and a 10-second cellular interruption followed by 180 seconds of observation. Application HTTPS recovered after the interruption, while the strict upstream connectivity check retained an endpoint-specific degraded result. This device evidence belongs to that candidate; the newer implementation pinned above has separate CI evidence.

Broader OEM coverage, minimum Android/WebView versions and sustained mobile performance remain open; see [verification](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/VERIFICATION.md), [performance](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/PERFORMANCE.md) and [Issue tracking](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/ISSUE_TRIAGE_2026-11-06.md).

## Build the maintained implementation

```
git clone --recurse-submodules https://github.com/LIghtJUNction/MagicNet.git
cd MagicNet
git submodule update --init --recursive generated/magicnet-android
cd generated/magicnet-android
kam build -j 2

```

Follow the [build guide](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/generated/magicnet-android/docs/build.md) for the pinned Rust, Go, Node, Java and Android toolchains. The complete local package is `generated/magicnet-android/dist/MagicNet.zip` relative to the primary repository.

## Rebuild from the recipe

Install Git and the Recipkg CLI, then render the complete requirements for an implementation agent:

```
set -eu
recipkg check recipes/magicnet
recipe_tmp="$(mktemp -d)"
trap 'rm -rf "$recipe_tmp"' EXIT
recipkg pack recipes/magicnet -o "$recipe_tmp/magicnet.recipe.tar.gz"
recipkg check "$recipe_tmp/magicnet.recipe.tar.gz"
recipkg build "$recipe_tmp/magicnet.recipe.tar.gz" --lang zh-CN

```

`recipkg build` renders a prompt. The agent must implement the product and execute [ACCEPTANCE.md](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/ACCEPTANCE.md). Independent reconstruction starts with an empty implementation directory and the complete Markdown dependency closure; its permitted external assets are defined in the recipe. Keep `.env`, subscriptions, credentials and private device data outside source, archives and prompts.

The eight packages cover the product, control plane, network runtime, packet engine, routing policy, web console, module delivery and shared quality requirements. [DEPENDENCIES.md](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/DEPENDENCIES.md) maps their responsibilities.

## Development and release

Update affected recipes, interfaces and acceptance cases with behavior changes. Verify and push source changes before updating the primary repository's gitlink. [Build and release MagicNet](https://github.com/LIghtJUNction/MagicNet/actions/workflows/release.yml) supports `build`, `verify` and `publish`, version bumping and exact versions; [releasing.md](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/docs/releasing.md) owns the inputs and recovery procedure.

Local checks:

```
python3 scripts/check-recipes.py
python3 scripts/test-release.py
python3 scripts/test-release-plan.py
python3 scripts/test-check-recipes.py

```

## Sources and license

[SOURCE_AUDIT.md](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/SOURCE_AUDIT.md) records inspected source; [PROVENANCE.md](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/recipes/magicnet/PROVENANCE.md) retains attribution and historical anchors, including the v1.8.0 import. MagicNet uses the [MIT License](https://github.com/LIghtJUNction/MagicNet/blob/df17f2dd29795f0fbcde28dc21e0e556d1c21c55/LICENSE); third-party components retain their own licenses.
