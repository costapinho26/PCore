# PCore · Performance Studio

**Seu PC, no seu ritmo.** Monitoramento em tempo real, otimização guiada, controle de latência e manutenção do Windows em um só aplicativo gratuito, com nova interface **WebView2 Gaming Sleek** acelerada por GPU (60–120 FPS) nos modos escuro e claro.

O PCore reúne telemetria do sistema, recomenda ajustes compatíveis com o seu uso e permite revisar cada alteração com backup, Pontos de Restauração VSS e rollback completo antes de aplicar.

## Baixar e instalar

[**Baixar instalador online**](https://github.com/costapinho26/PCore/releases/latest/download/PCore-Install.exe) · [Downloads e detalhes](https://github.com/costapinho26/PCore/releases/latest)

O instalador online (`PCore-Install.exe`), redesenhado no visual **Pro Gamer** (Carbon Stealth + Plasma Indigo/Cyan), consulta a versão estável mais recente publicada no GitHub e verifica assinatura digital e SHA-256 antes de instalar. Requer internet. Encerre o PCore pela bandeja antes de instalar ou atualizar.

## O que você encontra no PCore 2.0.0

- **Nova interface WebView2 Gaming Sleek (60–120 FPS):** acelerada por GPU com tipografia offline embutida (`Plus Jakarta Sans` + `JetBrains Mono`), busca rápida `Ctrl+K`, alternância instantânea Claro/Escuro e fallback otimizado para WinForms.
- **Visão geral e telemetria real:** painel ao vivo de CPU, RAM e GPU com gráficos luminosos, atalhos rápidos (`Liberar memória agora`, `Game Mode`, `Timer Resolution`), resumo de hardware, telemetria de GPU NVIDIA nativa via NVML (`nvml.dll`) e captura de **FPS / 1% Low / stutter** via **PresentMon ETW** com histórico de sessões.
- **NVIDIA DRS e AMD ADLX GPU Tuners:** ajustes reversíveis dedicados para placas NVIDIA (DRS) e AMD (ADLX), além de **afinidade de CPU por título**.
- **Suspensão inteligente de coleta:** reduz a telemetria pesada automaticamente durante jogos em tela cheia (Game Mode) ou quando o PCore está minimizado, na bandeja ou fora da Visão geral.
- **PC Boost e BIOS Advisor:** análise local de hardware, Windows e aplicativos com perfis recomendados para Jogos ou Trabalho nos níveis Seguro, Moderado e Extremo, revisão item a item, restauração e orientações de otimização no **BIOS Advisor**.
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
