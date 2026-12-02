# ADR-001 · Telemetria em Kernel Linux (eBPF) e Linhagem de Processos

- **Status:** Implementado e validado
- **Foco:** EDR · Linux Kernel · eBPF CO-RE · Threat Detection

## Contexto
Monitorar servidores apenas por logs de aplicação ou varredura periódica de `/proc` cria dois pontos cegos clássicos para atacantes:
1. **Processos efêmeros** (scripts curtos que executam e encerram em milissegundos) desaparecem antes de uma leitura em userspace.
2. **Reciclagem de PID** permite que identificadores se repitam ao longo do tempo, quebrando a árvore causal de um incidente.

## Decisão
Capturar eventos diretamente no **Kernel Linux via eBPF CO-RE** (`execve`, `openat`, `dup2`, `connect` e chamadas sensíveis de memória), identificando cada processo pela tupla imutável `(pid, start_boottime)` vinculada ao processo pai `(ppid, parent_start_time)`.

Além disso, descartes de buffer entre kernel e userspace são contabilizados explicitamente — o EDR nunca fica "cego em silêncio".

## Resultado
- Visibilidade confiável da cadeia de ataque (ex.: servidor web gerando shell e abrindo arquivos sensíveis) mesmo para comandos que duram milissegundos.
- Baixo overhead operacional em servidores Linux de produção.
