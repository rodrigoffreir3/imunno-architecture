# Imunno System · Linux EDR (eBPF + Behavioral Machine Learning)

![Linux Kernel](https://img.shields.io/badge/Linux%20Kernel-eBPF%20CO--RE-4A6FA5?style=for-the-badge&logo=linux&logoColor=white)
![Detection](https://img.shields.io/badge/Detection-Behavioral%20ML%20%26%20Zero--Day-256B4B?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-C%20%7C%20Go%20%7C%20eBPF%20%7C%20gRPC-1F1E1B?style=for-the-badge)
![INPI](https://img.shields.io/badge/Registro%20INPI-512025006506--0-7A5200?style=for-the-badge)

[![Abrir Demo Interativa](https://img.shields.io/badge/%E2%96%B6%20Abrir%20Demo%20Interativa-Imunno%20EDR%20(30s)-4A6FA5?style=for-the-badge)](https://rodrigofreire.dev.br/imunno-demo/)
[![Ver Portfólio Técnico](https://img.shields.io/badge/Portf%C3%B3lio-rodrigofreire.dev.br-1F1E1B?style=for-the-badge)](https://rodrigofreire.dev.br/projetos/imunno-system/)

> **EDR (Endpoint Detection & Response) em nível de Kernel Linux** que aprende a rotina normal de cada servidor e detecta desvios comportamentais e ataques inéditos (**zero-day**) via **Machine Learning** e **Cyber Deception** — sem depender de assinaturas estáticas.

---

## O que este repositório é (e o que fica privado)

Este repositório é a **vitrine pública de arquitetura e engenharia** do **Imunno System** (software proprietário registrado no **INPI sob Nº `512025006506-0`**).

- **Público aqui:** arquitetura de alto nível, decisões de engenharia (ADRs) e [Demo Replay Interativa sanitizada](https://rodrigofreire.dev.br/imunno-demo/).
- **Privado (core comercial):** código-fonte do agente, extrator/modelos de **Machine Learning**, Memória do Normal, datasets brutos e regras internas de decepção.
- **Quer inspecionar código real meu em Kernel Linux?** Veja o [**SyscallCage**](https://github.com/rodrigoffreir3/syscallcage) — meu projeto **open source (MPL-2.0)** em **Rust + Aya eBPF / BPF LSM** para contenção determinística de agentes de IA.

---

## Por que o Imunno existe

Defesas tradicionais baseadas em assinaturas falham diante de ataques **Living-off-the-Land (LotL)**, scripts ofuscados, ataques **zero-day** e agentes autônomos de IA que adaptam comandos em tempo real.

O **Imunno System** resolve esse problema em 4 camadas independentes:

1. **Telemetria em Kernel Linux (eBPF CO-RE):** observa chamadas reais do sistema operacional (execução de processos, abertura de arquivos sensíveis, conexões de rede e redirecionamento de shell) diretamente no kernel, com linhagem de processos imune à reciclagem de PID.
2. **Detecção Comportamental com Machine Learning:** aprende o padrão normal específico de cada servidor e identifica desvios inéditos sem precisar de assinatura prévia, mantendo padrões novos em quarentena até confirmação do operador.
3. **Cyber Deception (Honeytokens):** iscas coerentes fora da superfície pública que transformam exploração pós-intrusão em alerta de alta confiança.
4. **Explicabilidade com Evidência:** o painel (**Imunno Live**) traduz alertas técnicos em linguagem clara, vinculando cada afirmação ao evento original observado no kernel.

---

## Arquitetura Geral

```mermaid
flowchart LR
    K["Kernel Linux (eBPF CO-RE)<br/>Processos · Arquivos · Rede"] --> A["Agente EDR (Go)<br/>Linhagem & Janelas Comportamentais"]
    A --> ML["Behavioral Machine Learning<br/>+ Memória do Normal por Host"]
    A --> HD["Cyber Deception<br/>Honeytokens & Contenção"]
    ML --> C["Transporte Seguro (mTLS / gRPC)"]
    HD --> C
    C --> UI["Imunno Live<br/>Telemetria · Duelo · Evidências"]
```

---

## Origem Real dos Dados (Produção + Laboratório Ofensivo)

Um dos maiores erros em projetos de **Detection Engineering** com ML é treinar modelos apenas com dados artificiais. No Imunno, a arquitetura e o aprendizado foram construídos com **dados reais coletados em duas frentes**:

- **Servidores Linux reais em produção:** coletas contínuas de rotina normal em servidores web e de aplicações com tráfego e usuários reais, expondo o detector ao ruído real da internet (manutenção de sistema, picos legítimos e varreduras reais).
- **Laboratório Ofensivo Controlado (Coliseu):** ambiente isolado onde cenários do **MITRE ATT&CK / Atomic Red Team** e modelos comerciais de IA executam cadeias ofensivas reais contra alvos Linux controlados, com validação anti-*data leakage* e controle de integridade.

> **Compromisso Zero Trust:** nenhum dado real de produção, IP, credencial, chave ou log bruto é publicado neste repositório ou na demo online. Todo conteúdo público é anonimizado e auditado antes do deploy.

---

## Decisões de Engenharia (ADRs)

Leituras curtas (2 minutos cada) documentando os principais desafios técnicos resolvidos no projeto:

- [ADR-001 · Telemetria em Kernel Linux (eBPF) e Linhagem de Processos](docs/adr/001-kernel-ebpf-process-lineage.md)
- [ADR-002 · Machine Learning Comportamental, Zero-Day e Quarentena](docs/adr/002-behavioral-ml-and-normal-memory.md)
- [ADR-003 · Dados de Produção Real vs. Laboratório Ofensivo (Anti-Leakage)](docs/adr/003-real-production-and-adversarial-lab.md)

---

## Competências Demonstradas

`EDR` · `Detection Engineering` · `Linux Kernel` · `eBPF / BPF LSM` · `Behavioral Machine Learning` · `Zero-Day Detection` · `Cyber Deception` · `MITRE ATT&CK` · `AI Security` · `Zero Trust` · `Go` · `C` · `Rust` · `mTLS / gRPC`

---

## Contato Técnico

- **Autor:** Rodrigo Freire — Cibersegurança, Kernel Linux (eBPF) e Segurança de IA
- **Portfólio & Pesquisas:** [rodrigofreire.dev.br](https://rodrigofreire.dev.br)
- **Demo Interativa:** [rodrigofreire.dev.br/imunno-demo](https://rodrigofreire.dev.br/imunno-demo/)
- **Open Source (Kernel):** [github.com/rodrigoffreir3/syscallcage](https://github.com/rodrigoffreir3/syscallcage)
- **E-mail:** `contato@imunnosystem.com`
