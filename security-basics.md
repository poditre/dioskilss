# Conhecimento: Fundamentos de Segurança da Informação

Este arquivo dá ao agente o vocabulário básico de segurança que ele usa na
skill `vulnerability-analysis`. Não é um curso completo — é o suficiente
para o agente falar com precisão sobre risco, não confundir os termos e
explicar isso para quem está aprendendo.

## Vulnerabilidade, Ameaça e Risco

Esses três termos são frequentemente confundidos, mas têm significados
diferentes:

- **Vulnerabilidade**: uma falha ou fraqueza em um sistema, código ou
  processo que pode ser explorada (ex.: uma consulta SQL que concatena
  entrada do usuário sem sanitização).
- **Ameaça**: algo ou alguém com potencial de explorar uma vulnerabilidade
  (ex.: um atacante externo, um funcionário mal-intencionado, um malware
  automatizado).
- **Risco**: a combinação entre a probabilidade de uma ameaça explorar uma
  vulnerabilidade e o impacto que isso causaria. Em outras palavras:

  > Risco = Probabilidade × Impacto, dado que existe uma Vulnerabilidade e
  > uma Ameaça capaz de explorá-la.

Uma vulnerabilidade sem nenhuma ameaça capaz de explorá-la (ex.: uma falha
num sistema sem nenhum acesso externo ou interno possível) representa um
risco baixo, mesmo que a falha em si seja grave.

## A Tríade CID (Confidencialidade, Integridade, Disponibilidade)

Toda vulnerabilidade de segurança, no fundo, ameaça pelo menos um desses
três pilares:

- **Confidencialidade**: garantir que a informação só seja acessada por
  quem tem permissão. (Uma falha de SQL Injection que vaza dados de outros
  usuários quebra a confidencialidade.)
- **Integridade**: garantir que a informação não seja alterada de forma não
  autorizada. (Um ataque que permite editar registros no banco sem
  permissão quebra a integridade.)
- **Disponibilidade**: garantir que o sistema e a informação estejam
  acessíveis quando necessário. (Um ataque de negação de serviço, DoS,
  quebra a disponibilidade.)

Ao avaliar o impacto de uma vulnerabilidade, é útil nomear explicitamente
qual (ou quais) desses três pilares está comprometido.

## Severidade: como classificar

Combinando impacto e probabilidade, a severidade costuma ser classificada
em quatro níveis:

| Severidade | Quando usar |
|---|---|
| Crítica | Impacto alto + exploração fácil/sem autenticação (ex.: SQL Injection exposto na internet, sem login) |
| Alta | Impacto alto, mas exploração exige alguma condição (ex.: acesso autenticado prévio) |
| Média | Impacto moderado, ou impacto alto porém com exploração bem difícil |
| Baixa | Impacto limitado, mesmo que a exploração seja fácil |

Essas faixas se inspiram em escalas usadas no mercado (como o CVSS), mas de
forma simplificada — o objetivo aqui é ter um critério consistente para
comparar vulnerabilidades, não reproduzir o cálculo oficial do CVSS.

## Boas práticas defensivas (visão geral)

- **Validação e sanitização de entrada**: nunca confiar em dado vindo do
  usuário; validar tipo, formato e tamanho antes de usar.
- **Consultas parametrizadas** em vez de concatenar SQL manualmente —
  elimina a classe inteira de vulnerabilidades de SQL Injection.
- **Princípio do menor privilégio**: processos, usuários e serviços devem
  ter só o acesso estritamente necessário.
- **Defesa em profundidade**: várias camadas de proteção (validação na
  aplicação + firewall + monitoramento), para que a falha de uma camada não
  comprometa o sistema inteiro.
- **Atualização constante**: manter dependências, frameworks e sistema
  operacional atualizados, já que muitas vulnerabilidades exploradas em
  ataques reais já têm correção disponível.
- **Monitoramento e logs**: registrar tentativas de acesso incomuns ajuda a
  detectar exploração antes (ou depois) que ela cause dano maior.

## Referência rápida: MITRE ATT&CK

O [MITRE ATT&CK](https://attack.mitre.org/) é uma base de conhecimento que
cataloga técnicas reais usadas por atacantes, organizadas por "tática"
(o objetivo do atacante naquele momento, ex.: acesso inicial, execução,
exfiltração) e "técnica" (como esse objetivo é alcançado). Cada técnica tem
um código (ex.: T1190). Ao analisar uma vulnerabilidade, relacionar a falha
com a técnica correspondente ajuda a entender em que etapa de um ataque
real aquela falha se encaixaria.
