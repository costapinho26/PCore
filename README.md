# PCore · Performance Studio

**Seu PC, no seu ritmo.** Monitoramento em tempo real, otimização guiada, controle de latência e manutenção do Windows em um só aplicativo gratuito, com a nova interface **Obsidian Telemetry Studio** acelerada por GPU (60–120 FPS) nos modos escuro e claro.

O PCore reúne telemetria do sistema, recomenda ajustes compatíveis com o seu uso e permite revisar cada alteração com backup, Pontos de Restauração VSS e rollback completo antes de aplicar.

## Baixar e instalar

[**Baixar instalador online**](https://github.com/costapinho26/PCore/releases/latest/download/PCore-Install.exe) · [Downloads e detalhes](https://github.com/costapinho26/PCore/releases/latest)

O instalador online (`PCore-Install.exe`), redesenhado no visual **Pro Gamer** (Carbon Stealth + Plasma Indigo/Cyan), consulta a versão estável mais recente publicada no GitHub e verifica assinatura digital e SHA-256 antes de instalar. Requer internet. Encerre o PCore pela bandeja antes de instalar ou atualizar.

## O que você encontra no PCore 2.1.0

- **Redesign Obsidian Telemetry Studio (60–120 FPS):** novo ícone esculpido (9 resoluções), tipografia offline `Space Grotesk` + `Plus Jakarta Sans` + `JetBrains Mono`, paleta de comandos `Ctrl+K` estilo Raycast, barra lateral recolhível, alternância instantânea Claro/Escuro, botão rápido de RAM e seletor rápido de Plano de Energia na Visão geral.
- **PCore Game AI Engine por jogo:** analisa engine, gargalo (CPU/GPU/RAM/1% Low), bateria e histórico de FPS de cada jogo para aplicar perfil ideal, preferência DirectX GPU Alto Desempenho por executável e limpeza de Standby pré-jogo — 100% seguro para anti-cheat.
- **Novo hub Pós-Formatação:** instalador oficial Winget (19 pacotes curados), limpeza de Shader Cache GPU (DirectX/NVIDIA/AMD), reparo DISM/SFC, reset de Windows Update e consulta oficial somente leitura de licença (`slmgr.vbs /xpr` + atalho para Configurações de Ativação).
- **PC Boost Extremo profundo e BIOS Advisor:** 54 sugestões em Jogos / 47 em Trabalho, scan automático em somente leitura, filtros KPI clicáveis, destaque verde para ajustes já ativos no PC, persistência do perfil, revisão item a item, restauração e orientações no **BIOS Advisor**.
- **Visão geral e telemetria real:** painel ao vivo de CPU, RAM e GPU com gráficos luminosos, atalhos rápidos (`Liberar memória agora`, `Game Mode`, `Timer Resolution`, troca rápida de Plano de Energia), resumo de hardware, telemetria de GPU NVIDIA nativa via NVML (`nvml.dll`) e captura de **FPS / 1% Low / stutter** via **PresentMon ETW** com histórico de sessões.
- **NVIDIA DRS e AMD ADLX GPU Tuners:** ajustes reversíveis dedicados para placas NVIDIA (DRS) e AMD (ADLX), além de **afinidade de CPU por título**.
- **Suspensão inteligente de coleta:** reduz a telemetria pesada automaticamente durante jogos em tela cheia (Game Mode) ou quando o PCore está minimizado, na bandeja ou fora da Visão geral.
- **Game Mode e ProBalance:** detecção automática de jogos em segundo plano com **transparência anti-cheat**, lista curada de apps em segundo plano, perfis contextuais, **ProBalance**, pausa temporária do Windows Update (`wuauserv`) e restauração ao encerrar o jogo.
- **App Tuner:** ajustes dedicados para aplicativos e navegadores compatíveis, com medição e limpeza de cache reversível via backup.
- **Tweaks (catálogo expandido com 116 tweaks):** otimizações do Windows com presets (**Personalizado**, **Privacidade**, **Jogos**, **Trabalho**), filtros, leitura de estado no Registro e rollback, com execução nativa em C# (registro, serviços, cache e scripts temporários em arquivo).
- **Debloat e Limpeza:** central unificada com **Apps & Windows**, gerenciador de **Inicialização** e **Limpeza & Disco** em **11 categorias + DriverStore + saúde SMART**.
- **Proteção e reversibilidade:** **Pontos de Restauração VSS**, **Boot Guard** para ajustes de alto impacto e **Activity Journal** (Journal de atividades) com exportação `rollback.json`.
- **Memória e atalhos globais:** limpeza de RAM e lista de espera (`EmptyWorkingSet` e standby), agendamento automático na bandeja com limite configurável, atalhos globais (`Ctrl+Shift+M` / `Ctrl+Shift+S`) e gerenciador de **Processos** integrado (com varredura Win32 rápida, ajuste de prioridade e suspensão/retomada protegida).
- **Rede:** benchmark com **7 provedores DNS** IPv4 (incluindo **Control D** e **NextDNS**), troca reversível de DNS, limpeza de cache, **teste de Bufferbloat** e **Ping ao vivo** com medição contínua de latência, média, jitter e perda de pacotes.
- **Latência:** controle real de **Timer Resolution** (`0,50 ms` / `1,00 ms` via `NtSetTimerResolution`), medição de precisão de `Sleep(1)` e **Benchmark CPU / RAM** integrado.
- **Inicialização e instância única:** inicialização automática com o Windows sem prompt UAC via Agendador de Tarefas e instância única com reativação imediata da janela já aberta.
- **Atualizações assinadas:** verificação automática via canal oficial no GitHub com assinatura RSA e SHA-256.
