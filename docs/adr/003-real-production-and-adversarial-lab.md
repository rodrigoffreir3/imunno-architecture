# ADR-003 · Coletas em Produção Real vs. Laboratório Ofensivo (Anti-Leakage)

- **Status:** Adotado como padrão de validação
- **Foco:** Detection Engineering · MITRE ATT&CK · AI Security · Validação Empírica

## Contexto
Modelos treinados exclusivamente em laboratório sintético apresentam métricas infladas que colapsam quando encontram o ruído real de um servidor em produção.

## Decisão
Separar e cruzar **duas fontes reais de coleta**:
1. **Produção real:** coleta de telemetria em servidores Linux reais operando aplicações e websites com tráfego e usuários reais (para calibrar falsos positivos sob carga real).
2. **Laboratório Ofensivo Controlado (Coliseu):** execução automatizada de técnicas do **MITRE ATT&CK / Atomic Red Team** e agentes autônomos de IA contra alvos isolados, com controles negativos (permutação de rótulos) e verificação de integridade por hash criptográfico.

## Proteção de Dados (Zero Trust)
Todos os datasets brutos permanecem exclusivamente em ambiente privado fora do controle de versão. Nenhuma credencial, IP real, hostname de produção ou log não sanitizado entra em repositórios públicos ou demonstrações online.
