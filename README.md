# Skills do NIP para Codex

[**Baixar o pacote completo em ZIP**](https://github.com/lopinhod21/nip-skills/archive/refs/heads/main.zip) · [Ver exemplo de fluxograma](.agents/skills/diagram-design/assets/example-flowchart.html)

Use as cinco skills para transformar relatos e evidências em fluxos de processo, matrizes de riscos, controles e relatórios. O pacote reúne as instruções do NIP e as ferramentas que as complementam. Os exemplos usam situações fictícias.

## Instalação no Windows

1. Baixe o ZIP e escolha **Extrair tudo**. Abra a pasta `nip-skills-main`.
2. Crie uma pasta de trabalho separada para o projeto. Copie para ela a pasta inteira `.agents` e o arquivo `AGENTS.md`. Se necessário, ative **Exibir > Mostrar > Itens ocultos**.
3. Se já houver um `AGENTS.md`, preserve o arquivo e incorpore as instruções do [modelo](AGENTS.md). Se já houver skills com os mesmos nomes, compare as versões antes de substituir qualquer pasta.
4. Abra a pasta de trabalho no Codex e inicie uma conversa nova. O arquivo `AGENTS.md` orienta o uso das skills nesse projeto.
5. Faça o exercício abaixo antes de usar documentos internos.

Quem usa Git também pode obter o pacote com o comando abaixo. Mantenha os arquivos de trabalho em outra pasta para evitar a publicação acidental de dados.

```powershell
git clone https://github.com/lopinhod21/nip-skills.git
```

## Identidade visual da Objetiva Atacadista

O pacote interno inclui `tokens.json` e `Papel Timbrado.pdf` em `.agents/skills/nip-processos/assets/`. Ao copiar a skill para outro projeto interno, preserve essa pasta e seu `.gitignore`. A versão pública traz apenas as regras. Nessa instalação, copie os dois originais autorizados para a mesma pasta antes de gerar arquivos.

A [regra da identidade visual](.agents/skills/nip-processos/SKILL.md#identidade-visual-e-papel-timbrado) vale para novos projetos e arquivos. Mantenha os originais, o ZIP interno e as entregas da empresa fora de repositórios públicos.

## Dossiês executivos

Ao pedir um dossiê, o Codex usa o [guia de redação e diagramação](.agents/skills/nip-processos/references/dossie.md) e o [modelo editável](.agents/skills/nip-processos/assets/dossie.html). O modelo contém campos para preenchimento e depende dos recursos locais da identidade visual. As análises de processos continuam seguindo o modelo com três fluxogramas.

> Prepare um dossiê para a diretoria sobre a revisão do cronograma. Separe entregas verificadas, pendências, impactos e decisões solicitadas. Use os registros anexos e sinalize dados ausentes.

## Primeiro exercício

Copie esta solicitação no Codex.

> Use $nip-processos. A área solicitante envia um pedido. Compras verifica se há orçamento. Se faltar orçamento, devolve o pedido para ajuste. Caso contrário, emite a ordem. A equipe diz que a coordenação aprova a ordem, mas não apresentou registro. Descreva o fluxo atual, destaque as pendências e proponha um controle.

Confira se a resposta identifica o retorno para ajuste, registra a aprovação como relato e indica qual evidência falta. O controle sugerido deve aparecer separado da prática atual.

## Qual skill usar

| Skill | Função | Quando chamar |
| --- | --- | --- |
| [nip-processos](.agents/skills/nip-processos/SKILL.md) | Aplica o método do NIP e separa fatos, relatos, propostas e pendências. | Entrevistas, riscos, controles, responsabilidades, maturidade e relatórios. |
| [grc-auditoria](.agents/skills/grc-auditoria/SKILL.md) | Verifica evidências, responsabilidades, segregação de funções, privacidade e indicadores. | Revisão obrigatória em mapeamentos, análises de riscos, auditorias e relatórios de processos. |
| [diagram-design](.agents/skills/diagram-design/SKILL.md) | Gera diagramas em HTML com gráficos vetoriais SVG e oferece exemplos e verificadores. | Fluxogramas, raias por papel, mapas de calor e análises de causas. |
| [caveman](.agents/skills/caveman/SKILL.md) | Encurta as respostas e preserva dados técnicos. | Comunicação direta durante o trabalho. |
| [ponytail](.agents/skills/ponytail/SKILL.md) | Reaproveita o que existe e mantém as verificações necessárias. | Soluções simples e completas no nível `full`. |

Para instalar uma skill individual, copie a respectiva pasta completa de `.agents/skills/` para o mesmo caminho no projeto. Chame-a pelo nome com `$`. O modelo de `AGENTS.md` pressupõe as cinco instaladas.

## Exemplos de uso

**Fluxo atual e proposta**

> Use $diagram-design para representar o pedido do exercício em raias por papel. Rotule as saídas das decisões. Mostre a aprovação pendente de confirmação e descreva o fluxo em texto.

**Matriz de riscos e controles**

> Use $nip-processos e $grc-auditoria. Para cada etapa, relacione causa, evento, consequência, controle existente, evidência e melhoria proposta. Identifique obrigações aplicáveis e marque o que depende de confirmação.

**Responsabilidades**

> Monte uma matriz RACI. Mostre quem executa (R), responde pela decisão (A), é consultado (C) e recebe informação (I). Marque papéis desconhecidos como “a confirmar”.

**Revisão de relatório**

> Guarde uma cópia do HTML original. Simplifique apenas o texto. Preserve títulos, tabelas, três fluxogramas, identificadores, links e aparência. Compare as versões e informe diferenças.

## Arquivos que a equipe fornece

- Para reproduzir o padrão HTML, forneça localmente o modelo aprovado de admissão de 17/12/2026 com os três fluxogramas. Para revisar um relatório existente, forneça o original.
- Para avaliar maturidade, forneça a metodologia, os critérios e as evidências. Uma lacuna de evidência fica pendente, sem nota.
- Para itens legais, confira a fonte oficial vigente no período analisado. Registre dispositivo, etapa e evidência no próprio item. Se faltar confirmação, use “base legal a confirmar” e explique a pendência.

O pacote exclui os manuais internos, o modelo real, as planilhas e os dados de colaboradores. Use apenas material autorizado no ambiente de trabalho. Em issues e contribuições públicas, use exemplos fictícios.

## Conferir um diagrama

As instruções em Markdown podem ser lidas sem Python. Para usar o verificador local, execute com Python 3 na raiz da pasta extraída.

```powershell
py -B .agents/skills/diagram-design/scripts/self_check.py .agents/skills/diagram-design/assets/example-flowchart.html
```

Para verificar seu arquivo, troque o último caminho pelo HTML gerado. Se o comando `py` estiver indisponível, use o executável local do Python 3. O resultado esperado começa com `OK`. Abra o HTML no navegador e confira textos, decisões e retornos. O verificador não valida regras de negócio. Para personalizar a identidade visual, siga a configuração inicial em [Diagram Design](.agents/skills/diagram-design/SKILL.md).

## Atualização e solução de problemas

Baixe o ZIP novamente ou execute `git pull --ff-only` na cópia clonada. Compare com as adaptações locais, guarde um backup e atualize as pastas necessárias. Abra uma nova conversa.

- **Skill ausente** — confira se o caminho é `.agents/skills/nip-processos/SKILL.md` a partir da pasta aberta. Evite uma pasta extra entre a raiz do projeto e `.agents`.
- **Estilo diferente do esperado** — confira o modelo fornecido e as instruções do projeto. Um exemplo genérico de diagrama serve apenas para demonstrar o formato.

## Origem e licenças

- **NIP** — `nip-processos` adapta o agente de diagramas do projeto para uso sem caminhos fixos. `grc-auditoria` complementa o método com a revisão de riscos e controles. O arquivo `AGENTS.md` reúne as orientações de ativação.
- [Diagram Design 2.6](https://github.com/cathrynlavery/diagram-design) de Cathryn Lavery — [MIT](.agents/skills/diagram-design/LICENSE). A versão distribuída acrescenta ao SKILL.md as regras de preservação dos relatórios do NIP.
- [Caveman](https://github.com/JuliusBrussee/caveman) de Julius Brussee — [licença](.agents/skills/caveman/LICENSE), [aviso](.agents/skills/caveman/NOTICE) e [licença MIT anterior](.agents/skills/caveman/LICENSE-MIT). Inclui apenas a skill de comunicação e os avisos.
- [Ponytail 5.4.0](https://github.com/DietrichGebert/ponytail) de DietrichGebert — [MIT](.agents/skills/ponytail/LICENSE). Inclui a skill principal.

As licenças dos componentes de terceiros se aplicam aos respectivos arquivos.
