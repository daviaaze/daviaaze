English · [Português](README.pt-BR.md)

Hi, I'm Davi, a senior backend engineer based in Londrina, Brazil (UTC-3). At work I build supplier and API integrations, event-driven systems and serverless backends on AWS with Node.js and TypeScript. My own machines run NixOS: I keep a homelab, maintain the desktop shell I use, and send fixes upstream when a tool I depend on breaks.

## Selected projects

- [dshell](https://github.com/daviaaze/dshell): the desktop shell I use on Hyprland, written in TypeScript with GTK4 and libadwaita. It started as a fork of [Shade](https://github.com/caioasmuniz/shade) and covers panels, quick settings, notifications, screen capture, the lock screen, a sign-in app and a screen-share picker. I test UI changes by scripting the shell inside throwaway headless Hyprland sessions.
- [VintageAtlas](https://github.com/daviaaze/VintageAtlas): a C# mod for Vintage Story servers that renders the world map and serves it on a web page with live player positions, heatmaps and a REST API. It is a rework of WebCartographer.
- [backspace-nix](https://github.com/daviaaze/backspace-nix): a NixOS module that runs [Backspace](https://github.com/TheZwiss/backspace), a self-hosted Discord alternative, with LiveKit, Podman, Nginx and ACME certificates. It also packages the Linux desktop client.

## Open source contributions

- [Shade](https://github.com/caioasmuniz/shade), the shell dshell started from: I added [Bluetooth quick settings](https://github.com/caioasmuniz/shade/pull/8), [audio and microphone controls](https://github.com/caioasmuniz/shade/pull/9) and [settings for the system usage indicator](https://github.com/caioasmuniz/shade/pull/10).
- [AnyPS5](https://github.com/boykopovar/AnyPS5), a tool that ports PS5 executables to Linux and Windows: a game samples one slice of a 637-slice texture array, and AnyPS5 took a snapshot of the whole array to serve it. [My fix takes a 13-slice window instead](https://github.com/boykopovar/AnyPS5/pull/9961), which cuts the snapshot from 2.67&nbsp;GB to 54.5&nbsp;MB. I also added [a headless mode that runs a game without a display server](https://github.com/boykopovar/AnyPS5/pull/28584), stopped [texture writeback from copying padding and untouched texels](https://github.com/boykopovar/AnyPS5/pull/28583) and made sure [shaders are validated again when a later pass changes them](https://github.com/boykopovar/AnyPS5/pull/28582).
- [Headplane](https://github.com/tale/headplane), a web UI for Headscale: [it finds the Headscale container again after Podman Quadlet recreates it](https://github.com/tale/headplane/pull/727), and [DNS records stay editable when Headscale's config is read-only](https://github.com/tale/headplane/pull/726), as it is on NixOS.
- [Orca](https://github.com/stablyai/orca), a desktop app for running coding agents: [the main window no longer draws a thin border on Linux tiling window managers](https://github.com/stablyai/orca/pull/64626), a fix I co-authored.

## Tools

<p>
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/typescript.svg" alt="TypeScript" title="TypeScript" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/nodejs.svg" alt="Node.js" title="Node.js" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/amazonwebservices-dark.svg">
    <img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/amazonwebservices.svg" alt="AWS" title="AWS" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/postgresql.svg" alt="PostgreSQL" title="PostgreSQL" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/mongodb.svg" alt="MongoDB" title="MongoDB" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/redis.svg" alt="Redis" title="Redis" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/apachekafka-dark.svg">
    <img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/apachekafka.svg" alt="Kafka" title="Kafka" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/rabbitmq.svg" alt="RabbitMQ" title="RabbitMQ" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/newrelic-dark.svg">
    <img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/newrelic.svg" alt="New Relic" title="New Relic" width="36" height="36"></picture>&nbsp;&nbsp;
  <picture><img src="https://raw.githubusercontent.com/daviaaze/daviaaze/main/assets/icons/nixos.svg" alt="NixOS" title="NixOS" width="36" height="36"></picture>
</p>

- At work: TypeScript, JavaScript, Node.js, C# and .NET, GraphQL · AWS (Lambda, EventBridge, Step Functions, SQS, SNS, DynamoDB, S3, ECS) · Kafka, RabbitMQ · PostgreSQL, MongoDB, Redis, SQL Server, Supabase · Docker, Pulumi, Terraform · New Relic, Datadog, Sentry, CloudWatch, PostHog · React, Next.js, Vue, React Native
- On my own machines: Rust · Linux, NixOS, Podman, Traefik, Nginx, Headscale, Tailscale · Prometheus, Grafana, Loki, Tempo, OpenTelemetry · GTK4, Hyprland

## Contact

[dev.daviaaze.com](https://dev.daviaaze.com) · [LinkedIn](https://www.linkedin.com/in/daviaaze/) · daviaaze@gmail.com
