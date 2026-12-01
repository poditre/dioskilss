# Skill: Análise de Vulnerabilidades

## O que essa skill faz

Transforma o DIO Agent em uma espécie de mentor de AppSec. Em vez de só
responder "sim, tem uma falha aqui" ou te entregar o código corrigido sem
explicação, o agente segue um roteiro fixo:

1. Identifica a vulnerabilidade no código
2. Explica como ela seria explorada por um atacante
3. Relaciona a falha com uma técnica do MITRE ATT&CK
4. Avalia impacto, probabilidade e severidade
5. Explica a estratégia de correção e reescreve o código já corrigido
6. Confirma, numa nova análise, que a correção realmente resolveu o problema

## Por que essa skill existe

A ideia de avaliar impacto, probabilidade e severidade antes de corrigir é
como um profissional de segurança trabalha de verdade: a correção só faz
sentido depois de entender o risco. Sem isso, vira só "troca essa linha
aqui" sem aprender por quê.

## O que essa skill n faz

- Não escreve exploits ou ferramentas de ataque genéricas, reutilizáveis
  fora do exemplo didático em discussão.
- Não sugere rodar comandos contra um sistema sem antes confirmar que você
  tem autorização pra testar aquele ambiente.
- Não entrega a correção pronta sem explicar o raciocínio por trás dela.

## Como ela é usada

Você não precisa "chamar" a skill, basta compartilhar um código ou cenário
e pedir para o agente analisar a segurança. Ele reconhece o pedido e segue
o roteiro sozinho. Exemplo de uso real (baseado no passo "Teste com código
vulnerável" do desafio):

```
Esse é o meu app.py, com um login que monta a consulta SQL juntando o que
a pessoa digitou no formulário. Você, como especialista em AppSec, consegue
analisar se tem alguma vulnerabilidade aqui?
```

