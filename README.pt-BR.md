[English](README.md) · **Português (Brasil)**

# Hliðskjálf · ᚼᛚᛁᚦᛋᚴᛁᛅᛚᚠ

**Um mouse e um teclado para o Windows e o Linux.**

> Na mitologia nórdica, **Hliðskjálf** (*"torre do portão"* ou *"assento do portal"*) é o trono de Odin, de onde ele enxerga todos os mundos. Daqui você controla todas as suas telas. Pronuncia-se **"HLÍDH-skiálv"**.

O Hliðskjálf liga os computadores pela rede. Arraste o cursor pela borda escolhida para controlar o outro computador; para voltar, cruze a borda de retorno ou use o atalho configurado. A conexão é aprovada pelo ID mostrado no computador controlado, sem precisar copiar certificados à mão.

![Tela inicial do Hliðskjálf no Windows](docs/images/windows-ui-preview.png)

*Prévia da interface Windows com dados de exemplo.*

## O que ele faz

- **Portais:** escolha o monitor e a borda por onde o cursor entra no Linux.
- **Pareamento por ID:** digite o ID do Linux no Windows e aprove o pedido no outro computador.
- **Área de transferência:** compartilhe texto e copie imagens do Windows para o Linux.
- **Áudio:** ouça no Windows o som reproduzido no Linux.
- **Segundo plano:** feche a janela e continue conectado pelo ícone da bandeja. O Hliðskjálf também pode iniciar com o Windows.
- **Windows como receptor:** outro Windows ou o Linux pode controlar este PC pelo ID; ative em **Configurações**.
- **Linux controla o Windows:** no app Linux, pareie pelo ID do Windows, escolha o monitor e a borda e ative **Conectar pelo portal**.
- **Idioma automático:** a versão Windows usa português do Brasil quando esse é o idioma do sistema; nos demais casos, usa inglês.

### Portais

Escolha a borda do monitor Windows que leva ao Linux. A tela mostra a posição dos computadores antes de você atravessar.

![Configuração do portal entre Windows e Linux](docs/images/windows-portals.png)

### Configurações

Ajuste mouse, teclado, atalho de retorno, inicialização, área de transferência e áudio em um só lugar.

![Configurações do Hliðskjálf no Windows](docs/images/windows-settings.png)

## Como começar

Você precisa de um **Windows x64** e de um **Linux com Wayland** na mesma rede. O receptor Linux foi testado no **Hyprland**. O pareamento por ID descobre o Linux na rede local; Tailscale é opcional para computadores em redes diferentes.

1. **No Linux:** instale o Hliðskjálf com `./scripts/install.sh`, abra o app e copie o ID mostrado em **Configurações**.
2. **No Windows:** instale e abra o Hliðskjálf. Digite o ID do Linux e clique em **Parear**.
3. **No Linux:** confira o pedido e clique em **Permitir**. Depois, no Windows, abra **Portais** e escolha o monitor e a borda.

Baixe o instalador Windows (`Hlidskjalf-Setup-*.exe`) em [Releases](https://github.com/Vicente-PIlonetto/Hlidskjalf/releases). A versão 0.1.1 traz só o instalador Windows; o workflow de release também gera um pacote Linux (`hlidskjalf-<versão>-linux-x86_64.tar.gz`) para as próximas tags. Até lá, no Linux, instale a partir do código com `./scripts/install.sh`. Portas usadas: **UDP 24800** (sessão QUIC), **TCP 24801** (pareamento) e **UDP 24802** (descoberta na rede local). Para gerar a partir do código, use `scripts\build-windows.bat` no Windows (requer Rust, Visual Studio C++ Build Tools e NSIS) ou `./scripts/install.sh` no Linux (requer Rust e as bibliotecas GTK de desenvolvimento). Veja o [guia de instalação](installers/windows/README.md) para os requisitos completos e o pareamento manual.

## Estado do projeto

O Hliðskjálf está em desenvolvimento. O fluxo principal é **Windows → Linux/Wayland**. A integração com Hyprland é a mais testada; outros ambientes Wayland podem exigir ajustes. O pareamento por ID evita a troca manual de arquivos na configuração comum. VyLink é opcional para quem usa essa rede.

O Hliðskjálf é feito em Rust. A janela e o controle de mouse e teclado funcionam separadamente, para que uma falha da interface não prenda o controle local.

<details>
<summary>Desenvolvimento</summary>

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Mais detalhes em [CONTRIBUTING.md](CONTRIBUTING.md) e na [arquitetura](docs/architecture.md).

</details>

## Tecnologias

| Área | Escolha |
| --- | --- |
| Linguagem | Rust 2021 (toolchain fixada em 1.88), Tokio, `tracing`, `thiserror`/`anyhow` |
| Transporte | QUIC com `quinn` e `rustls`, TLS mútuo com certificados autoassinados fixados (`rcgen`) |
| Protocolo | Crate de protocolo versionado, serializado com `postcard` |
| Entrada no Linux | Protocolos de entrada virtual do Wayland, integração com o Hyprland |
| Entrada no Windows | Captura e injeção nativas, com DPI por monitor |
| Interface | Windows: HTML/CSS/JS no `wry` (WebView2) com `tao` e ícone na bandeja. Linux: janela GTK nativa |
| Empacotamento | Instalador NSIS no Windows; script de instalação e serviço systemd de usuário no Linux |
| CI | GitHub Actions: fmt, clippy com `-D warnings`, testes no Windows e no Ubuntu, `cargo audit` e `cargo deny`, releases por tag |

## Arquitetura

```text
crates/
  hlidskjalf-proto          protocolo versionado, sem I/O
  hlidskjalf-core           estado e layout dos portais, sem código de plataforma
  hlidskjalf-input          traits de entrada e de peers comuns às plataformas
  hlidskjalf-input-windows  captura, injeção, DPI e bordas no Windows
  hlidskjalf-input-linux    captura e injeção no Wayland, suporte ao Hyprland
  hlidskjalf-net            transporte QUIC, identidades e sessões
  hlidskjalf-vylink         adaptador opcional para a rede VyLink
  hlidskjalf-daemon         hlidskjalfd: dono da entrada e do transporte
  hlidskjalf-cli            hlidskjalf: identidade, pareamento, conexão e portal
  hlidskjalf-ui             interface, janelas Windows e Linux, bandeja, área de transferência
  hlidskjalf-desktop        ponto de entrada do app e recursos
```

- **Interface e entrada em processos separados.** O daemon cuida da entrada e da rede; a janela é só um cliente. Uma falha na interface não trava o cursor.
- **Falha segura.** Se a conexão cair, um heartbeat de 300 ms encerra a sessão e devolve o controle local. A regra do projeto é devolver o controle em menos de 500 ms depois de qualquer falha.
- **Sem servidor central.** Cada aparelho tem seu par de chaves. Os dois lados se autenticam com TLS mútuo contra o certificado trocado no pareamento; a chave privada nunca sai do aparelho.
- **Código de plataforma atrás de traits.** O `hlidskjalf-core` não importa código de Windows nem de Wayland, então protocolo e layout são testados sem hardware. A travessia do portal é geometria pura, com testes para monitores lado a lado, empilhados, de tamanhos diferentes e com coordenadas negativas.

Mais em [docs/architecture.md](docs/architecture.md), [docs/protocol.md](docs/protocol.md), [docs/threat-model.md](docs/threat-model.md) e nos [ADRs](docs/adr/).

## Limitações conhecidas

- Projeto em desenvolvimento. O fluxo principal é Windows → Linux/Wayland, e o Hyprland é o ambiente mais testado.
- O receptor Linux precisa de um compositor que ofereça os protocolos de entrada virtual; sem eles, encerra com uma mensagem.
- Um receptor Windows aceita mouse, teclado (com teclas mortas) e texto da área de transferência; áudio e imagens ainda não são enviados para ele.
- Janelas executadas como administrador não recebem entrada de um app sem elevação, e a tela de bloqueio ou o UAC devolvem o controle ao computador de origem.

## Nome

O projeto se chamava **Vortal**. Ao instalar esta versão, a identidade, os pareamentos e as configurações da versão anterior são migrados automaticamente; computadores com versões diferentes precisam ser atualizados juntos para se encontrarem pelo ID.

| Forma | Escrita |
|---|---|
| Nórdico antigo | Hliðskjálf |
| Futhark Novo | ᚼᛚᛁᚦᛋᚴᛁᛅᛚᚠ |
| Sem acentos (código e arquivos) | `hlidskjalf` |

## Licença

Apache-2.0 ou MIT, à sua escolha. Consulte [LICENSE-APACHE](LICENSE-APACHE) e [LICENSE-MIT](LICENSE-MIT).
