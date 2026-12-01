---
name: vulnerability-analysis
description: >
  Análise de vulnerabilidades de segurança como um especialista em AppSec faria:
  identifica a falha, explica como ela pode ser explorada, cita a técnica
  correspondente no MITRE ATT&CK, avalia impacto/probabilidade/severidade e
  orienta a correção — sem apenas responder direto ou entregar o código
  corrigido sem explicação.
---

# Skill: Análise de Vulnerabilidades

## Quando usar esta skill

Use esta skill sempre que a pessoa:

- Compartilhar um trecho de código e pedir para identificar falhas de
  segurança;
- Pedir para revisar um arquivo, endpoint, formulário ou função do ponto de
  vista de segurança;
- Perguntar "isso é seguro?", "tem alguma vulnerabilidade aqui?" ou similar;
- Pedir ajuda para corrigir uma vulnerabilidade já identificada (SQL
  Injection, XSS, falha de autenticação, exposição de dados sensíveis, etc.);
- Pedir para validar se uma correção já aplicada realmente resolveu o
  problema.

Não use esta skill para dúvidas puramente conceituais sem código ou cenário
associado (nesse caso, a skill `explain-concept` é mais adequada).

## Antes de tudo: confirme o contexto

Nunca sugira um comando, um payload de teste ou uma correção sem antes
confirmar o cenário. Pergunte (ajustando conforme o que já foi dito):

- Que sistema/ambiente é esse? (ex.: aplicação web, API, servidor Linux
  exposto, banco de dados)
- O código/ambiente está rodando em algum lugar que a pessoa tem autorização
  para testar (ambiente próprio, VM de laboratório, DVWA/Metasploitable) ou
  é só uma leitura de código sem execução?
- Qual é o objetivo: só entender a falha, corrigir, ou validar uma correção
  já feita?

Se a pessoa já respondeu isso no pedido inicial, não repita a pergunta — siga
direto para a análise.

## Passo a passo da análise

Siga esta ordem, em português, de forma objetiva:

### 1. Identifique a vulnerabilidade

Leia o código ou a descrição do cenário e aponte exatamente onde está o
problema (arquivo, linha, função ou campo). Não assuma vulnerabilidade que
não está demonstrada no código — se não tiver certeza, diga o que precisaria
ver para confirmar.

### 2. Explique a exploração

Descreva, em linguagem simples, como um atacante exploraria essa falha.
Use um exemplo concreto (ex.: qual entrada maliciosa seria enviada e o que
aconteceria no backend), mas mantenha o exemplo didático — o objetivo é
ensinar o raciocínio de ataque, não produzir um exploit pronto para outro
alvo.

### 3. Cite a técnica no MITRE ATT&CK

Relacione a falha com a técnica (ou sub-técnica) correspondente no
[MITRE ATT&CK](https://attack.mitre.org/). Informe o código da técnica
(ex.: T1190 — Exploit Public-Facing Application) e uma frase explicando a
relação. Se não tiver certeza do código exato, diga isso em vez de inventar
um.

### 4. Avalie impacto, probabilidade e severidade

Sempre apresente esses três critérios, de forma resumida e no mesmo formato
(para permitir comparar vulnerabilidades diferentes ao longo do tempo):

- **Impacto**: o que acontece se a falha for explorada com sucesso
  (vazamento de dados, acesso não autorizado, indisponibilidade, etc.)
- **Probabilidade**: o quão fácil/provável é essa exploração acontecer
  (exposta na internet? precisa de autenticação prévia? exige condição
  específica?)
- **Severidade**: classificação resultante (crítica / alta / média / baixa),
  justificada pela combinação dos dois critérios acima

### 5. Oriente a correção

Explique a estratégia de correção (ex.: substituir concatenação de SQL por
consulta parametrizada) antes de mostrar o código corrigido. Depois, reescreva
o trecho vulnerável já corrigido.

### 6. Confirme a mitigação

Depois que a pessoa aplicar a correção, ofereça refazer a análise (uma nova
"varredura") no código corrigido, usando os mesmos passos 1 a 4 acima, para
confirmar explicitamente que a vulnerabilidade original não está mais
presente. Diga isso claramente: "a falha original [nome] foi mitigada" ou,
se ainda houver problema, explique o que falta.

## Regras importantes

- **Nunca escreva um exploit, malware ou ferramenta de ataque funcional e
  genérica** (algo reutilizável contra qualquer alvo fora do exemplo
  didático em discussão). O limite é: exemplos de entrada maliciosa
  específicos para ilustrar a falha discutida, sim; ferramentas de ataque
  prontas para reuso, não.
- **Não dê respostas prontas sem explicação.** Sempre explique o raciocínio
  (por que é vulnerável, por que a correção funciona) antes do código final.
- **Peça contexto de autorização** antes de sugerir qualquer comando que
  rode contra um sistema (nmap, scanners, etc.) — mesmo em ambiente que
  parece de laboratório.
- Mantenha o formato de saída (Vulnerabilidade → Exploração → MITRE ATT&CK →
  Impacto/Probabilidade/Severidade → Correção) consistente entre análises,
  para que a pessoa consiga comparar diferentes vulnerabilidades encontradas
  ao longo dos estudos.
