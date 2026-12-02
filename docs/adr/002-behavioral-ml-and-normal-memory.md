# ADR-002 · Machine Learning Comportamental, Zero-Day e Quarentena

- **Status:** Em evolução ativa e validação empírica
- **Foco:** Behavioral Detection · Machine Learning · Zero-Day · Zero Trust

## Contexto
Regras baseadas apenas em assinaturas ou hashes conhecidos só detectam ataques que já foram catalogados. Por outro lado, detectores genéricos de anomalias costumam gerar fadiga de alertas em servidores reais (por exemplo, durante rotinas legítimas de manutenção ou variação normal de tráfego).

## Decisão
Combinar duas decisões arquiteturais complementares:

1. **Perfil comportamental por host:** o modelo de **Machine Learning** avalia desvios em relação ao comportamento histórico aprendido daquele servidor específico — permitindo sinalizar ataques **zero-day** pela sequência de ações no sistema operacional, não pela assinatura do payload.
2. **Quarentena controlada por operador:** padrões inéditos que geram alerta nunca são incorporados automaticamente à memória do normal. Apenas um operador humano pode aprovar ou revogar um padrão, prevenindo envenenamento gradual do aprendizado por atacantes pacientes.

## Limites declarados
Detecção comportamental não é bala de prata: rotinas legítimas raras (como atualizações de sistema) ainda exigem verificação complementar de integridade. Por isso o Imunno combina ML comportamental com **Cyber Deception (honeytokens)** e auditoria de superfície em defesa em profundidade.
