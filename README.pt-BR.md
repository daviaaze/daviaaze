[English](https://github.com/daviaaze) · Português

Oi, sou o Davi, engenheiro de backend sênior em Londrina, PR (UTC-3). No trabalho construo integrações com fornecedores e APIs, sistemas orientados a eventos e backends serverless na AWS com Node.js e TypeScript. Minhas máquinas rodam NixOS: mantenho um homelab e o shell de desktop que uso, e mando correções para o upstream quando uma ferramenta de que dependo quebra.

## Projetos

- [dshell](https://github.com/daviaaze/dshell): o shell de desktop que uso no Hyprland, escrito em TypeScript com GTK4 e libadwaita. Começou como um fork do [Shade](https://github.com/caioasmuniz/shade) e cobre painéis, configurações rápidas, notificações, captura de tela, tela de bloqueio, um app de login e um seletor de compartilhamento de tela. Testo mudanças de interface automatizando o shell dentro de sessões headless descartáveis do Hyprland.
- [VintageAtlas](https://github.com/daviaaze/VintageAtlas): um mod em C# para servidores de Vintage Story que renderiza o mapa do mundo e o serve numa página web com a posição dos jogadores em tempo real, mapas de calor e uma API REST. É uma reformulação do WebCartographer.
- [backspace-nix](https://github.com/daviaaze/backspace-nix): um módulo NixOS que roda o [Backspace](https://github.com/TheZwiss/backspace), uma alternativa auto-hospedada ao Discord, com LiveKit, Podman, Nginx e certificados ACME. Também empacota o cliente desktop para Linux.

## Contribuições open source

- [Shade](https://github.com/caioasmuniz/shade), o shell de onde o dshell saiu: adicionei [configurações rápidas de Bluetooth](https://github.com/caioasmuniz/shade/pull/8), [controles de áudio e microfone](https://github.com/caioasmuniz/shade/pull/9) e [configurações do indicador de uso do sistema](https://github.com/caioasmuniz/shade/pull/10).
- [AnyPS5](https://github.com/boykopovar/AnyPS5), uma ferramenta que porta executáveis de PS5 para Linux e Windows: um jogo lê uma camada de um array de texturas com 637 camadas, e o AnyPS5 tirava um snapshot do array inteiro para atender a essa leitura. [Minha correção tira o snapshot só de uma janela de 13 camadas](https://github.com/boykopovar/AnyPS5/pull/9961), o que reduz o snapshot de 2,67&nbsp;GB para 54,5&nbsp;MB. Também adicionei [um modo headless que roda um jogo sem servidor gráfico](https://github.com/boykopovar/AnyPS5/pull/28584), evitei que [o writeback de texturas copie padding e texels não modificados](https://github.com/boykopovar/AnyPS5/pull/28583) e garanti que [os shaders sejam validados de novo quando um passe posterior os altera](https://github.com/boykopovar/AnyPS5/pull/28582).
- [Headplane](https://github.com/tale/headplane), uma interface web para o Headscale: [ele reencontra o container do Headscale depois que o Podman Quadlet o recria](https://github.com/tale/headplane/pull/727), e [os registros DNS continuam editáveis quando a configuração do Headscale é somente leitura](https://github.com/tale/headplane/pull/726), como acontece no NixOS.
- [Orca](https://github.com/stablyai/orca), um app desktop para rodar agentes de código: [a janela principal não desenha mais uma borda fina em gerenciadores de janelas tiling no Linux](https://github.com/stablyai/orca/pull/64626), uma correção da qual sou coautor.

## Ferramentas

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

- No trabalho: TypeScript, JavaScript, Node.js, C# e .NET, GraphQL · AWS (Lambda, EventBridge, Step Functions, SQS, SNS, DynamoDB, S3, ECS) · Kafka, RabbitMQ · PostgreSQL, MongoDB, Redis, SQL Server, Supabase · Docker, Pulumi, Terraform · New Relic, Datadog, Sentry, CloudWatch, PostHog · React, Next.js, Vue, React Native
- Nas minhas máquinas: Rust · Linux, NixOS, Podman, Traefik, Nginx, Headscale, Tailscale · Prometheus, Grafana, Loki, Tempo, OpenTelemetry · GTK4, Hyprland

## Contato

[dev.daviaaze.com](https://dev.daviaaze.com) · [LinkedIn](https://www.linkedin.com/in/daviaaze/) · daviaaze@gmail.com
