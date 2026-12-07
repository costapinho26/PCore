# PCore · Performance Studio

**Seu PC, no seu ritmo.** Monitoramento em tempo real, otimização guiada, controle de latência e manutenção do Windows em um só aplicativo gratuito, com visual **Pro Gamer** nos modos escuro e claro.

O PCore reúne telemetria do sistema, recomenda ajustes compatíveis com o seu uso e permite revisar cada alteração com backup antes de aplicar.

## Baixar e instalar

[**Baixar instalador online**](https://github.com/costapinho26/PCore/releases/latest/download/PCore-Install.exe) · [Downloads e detalhes](https://github.com/costapinho26/PCore/releases/latest)

O instalador online (`PCore-Install.exe`), redesenhado no visual **Pro Gamer** (Carbon Stealth + Plasma Indigo/Cyan), consulta a versão estável mais recente publicada no GitHub e verifica assinatura digital e SHA-256 antes de instalar. Requer internet. Encerre o PCore pela bandeja antes de instalar ou atualizar.

## O que você encontra no PCore 1.6

- **Visão geral:** painel ao vivo de CPU, RAM e GPU com gráficos luminosos, atalhos rápidos (`Liberar memória agora`, `Game Mode`, `Timer Resolution`), resumo de hardware e histórico recente. Inclui telemetria de GPU NVIDIA nativa via NVML (`nvml.dll`), sem spawn constante do `nvidia-smi` em segundo plano.
- **Suspensão inteligente de coleta:** reduz a telemetria pesada automaticamente durante jogos em tela cheia (Game Mode) ou quando o PCore está minimizado, na bandeja ou fora da Visão geral.
- **PC Boost:** análise local de hardware, Windows e aplicativos com perfis recomendados para Jogos ou Trabalho nos níveis Seguro, Moderado e Extremo, revisão item a item e restauração.
- **Game Mode:** detecção automática de jogos em segundo plano, perfis contextuais, pausa temporária do Windows Update (`wuauserv`), suspensão adaptativa segura de apps cadastrados e restauração ao encerrar o jogo.
- **App Tuner:** ajustes dedicados para aplicativos e navegadores compatíveis, com medição e limpeza de cache reversível via backup.
- **Tweaks:** catálogo amplo de otimizações do Windows com presets (**Personalizado**, **Privacidade**, **Jogos**, **Trabalho**), filtros, leitura de estado no Registro e rollback, com execução nativa em C# (registro, serviços, cache e scripts temporários em arquivo).
- **Debloat:** central unificada com **Apps & Windows**, gerenciador de **Inicialização** e **Limpeza & Disco**.
- **Memória:** limpeza de RAM e lista de espera (`EmptyWorkingSet` e standby), agendamento automático na bandeja com limite configurável de RAM automática e gerenciador de **Processos** integrado (com varredura Win32 rápida de processos em thread dedicada, ajuste de prioridade e suspensão/retomada protegida).
- **Rede:** benchmark de DNS IPv4, troca reversível de DNS, limpeza de cache e **Ping ao vivo** com medição contínua de latência, média, jitter e perda de pacotes.
- **Latência:** controle real de **Timer Resolution** (`0,50 ms` / `1,00 ms` via `NtSetTimerResolution`), medição de precisão de `Sleep(1)` e **Benchmark CPU / RAM** integrado.
- **Inicialização e instância única:** inicialização automática com o Windows sem prompt UAC via Agendador de Tarefas e instância única com reativação imediata da janela já aberta.
- **Atualizações assinadas:** verificação automática via canal oficial no GitHub com assinatura RSA e SHA-256.

## Você escolhe o que mudar

Todos os ajustes permitem revisão antes de aplicar e preservam os valores anteriores para restauração. O aplicativo não lê temperaturas de hardware nem promete ganho fixo de FPS sem medição.

## Requisitos e suporte

Windows 10/11 de 64 bits. Acesso à internet para consultar e baixar atualizações. Algumas alterações exigem privilégios de administrador e podem pedir novo login ou reinício.

Encontrou um problema? [Abra uma issue](https://github.com/costapinho26/PCore/issues) informando a versão do PCore, seu hardware e os passos para reproduzir.
