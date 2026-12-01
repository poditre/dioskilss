# Como integrar esses arquivos no dio-agent

Depois de clonar o repositório base (`git clone
https://github.com/digitalinnovationone/dio-agent.git`), copie os arquivos
assim:

1. **Skill nova** — copie a pasta inteira:
   ```
   skills/vulnerability-analysis/  ->  dio-agent/skills/vulnerability-analysis/
   ```
   (contém `SKILL.md` e `README.md`)

2. **Arquivo de conhecimento** — copie o arquivo:
   ```
   agent/knowledge/security-basics.md  ->  dio-agent/agent/knowledge/security-basics.md
   ```

3. **Persona** — abra `dio-agent/agent/persona.md` e cole o conteúdo de
   `agent/persona-trecho-seguranca.md` no final do arquivo (ou na seção que
   fizer mais sentido, olhando como o arquivo original já está organizado).

4. **AGENTS.md** — abra `dio-agent/AGENTS.md`, encontre a tabela de skills
   e adicione uma linha:

   ```markdown
   | [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Analisa uma vulnerabilidade de segurança como um especialista em AppSec: explica a exploração, cita o MITRE ATT&CK, avalia impacto/probabilidade/severidade e orienta a correção |
   ```

5. Rode o `hermes` (ou o harness que você escolheu) no terminal, **aberto na
   pasta do projeto** (o próprio enunciado avisa sobre isso), e teste
   conversando com o agente sobre um código com SQL Injection.
