---
name: grc-auditoria
description: Valida riscos, controles e evidências em mapeamentos e auditorias de processos, matrizes RACI, avaliações de conformidade, revisões de indicadores como o IMP e relatórios de processos em texto ou HTML. Revisa dossiês executivos do NIP.
---

# GRC, Controles Internos e Auditoria de Processos

## Objetivo
Transformar mapeamentos operacionais em artefatos **auditáveis, consistentes e acionáveis**, eliminando achismos, ambiguidades de responsabilidade e lacunas de controle.

## Ordem de precedência com outras skills
- **`nip-processos`**: fornece estrutura de fluxo, etapas, atores e contexto do negócio.
- **`grc-auditoria` (esta skill)**: valida e enriquece o conteúdo com riscos, controles, evidências, SoD, conformidade e integridade de métricas.
- **`diagram-design`**: renderiza os fluxos e matrizes visuais preservando pontos de controle e exceções críticas.
- **`caveman` / `ponytail`**: mantêm a escrita direta e enxuta — **nunca** podem suprimir prazos, exceções, bases legais, responsáveis ou evidências.

---

## 1. Regra de ouro: Fato vs. Inferência vs. Lacuna
Em toda análise, classifique explicitamente as informações em três níveis:
1. **Fato confirmado:** tem evidência direta em fonte citada. Uma entrevista confirma o relato. Mantenha a execução como pendente até obter evidência da prática.
2. **Inferência técnica:** conclusão lógica do analista com base nos fatos (ex.: risco potencial, impacto provável).
3. **Lacuna / Pendente de validação:** informação ausente, divergente entre versões ou sem dono definido.

**Proibido:** inventar prazos, responsáveis, percentuais, bases legais, aprovações ou status de controle quando não houver lastro na fonte. Quando faltar dado, registre: *o que falta*, *quem deve responder* e *qual evidência comprova*.

---

## 2. Governança, Papéis e Segregação de Funções (RACI / SoD)
- Verifique se há **um único `Accountable` (A)** por processo ponta a ponta e por etapa crítica. Em decisões colegiadas, explicite a alçada ou separe as decisões. Marque papéis desconhecidos como “a confirmar”.
- Aponte explicitamente:
  - Múltiplos `A` ou papéis sobrepostos.
  - Rodízio/execução sem dono de padronização (risco em picos de demanda ou ausências).
  - Conflitos de **Segregação de Funções (SoD)** (ex.: quem cadastra também aprova ou libera pagamento).
  - Aprovações informais (WhatsApp, e-mail solto) e mudanças de escopo/data sem alçada formal.
- Mapeie com rigor as **transições entre áreas** (ex.: RH → DP, DP → Financeiro, DP → SST/Contabilidade): é onde ocorrem atrasos, falhas de critério e perda de rastreabilidade.

---

## 3. Análise de Riscos e Desenho de Controles
Para cada risco relevante, estruture obrigatoriamente:
- **Evento de risco:** o que pode dar errado.
- **Causa raiz:** por que pode acontecer (falha de sistema, processo, pessoa ou regra).
- **Impacto potencial:** operacional, legal/regulatório, financeiro, segurança/privacidade ou reputacional.
- **Controle existente:** se houver (e se é efetivo ou apenas intenção).
- **Lacuna de controle:** o que falta para mitigar adequadamente.

**Diferencie sempre:**
- **Melhoria de eficiência:** reduz tempo, custo ou retrabalho.
- **Controle de risco:** reduz probabilidade ou impacto de falha/descumprimento de forma verificável.

Todo **controle recomendado** deve conter:
1. O que previne ou detecta (**Preventivo** ou **Detectivo**).
2. Natureza (**Manual**, **Semiautomático** ou **Automático**).
3. **Responsável** (papel/área).
4. **Frequência** (por evento, diária, semanal, mensal).
5. **Evidência verificável** (recibo, log, ASO assinado, comprovante, protocolo, aprovação em sistema).

---

## 4. Conformidade, Privacidade (LGPD) e Segurança da Informação
Para cada obrigação, confira a fonte oficial vigente no período. Cite no próprio item o ato, número e ano quando houver, dispositivo, link oficial disponível, etapa e evidência. Se faltar confirmação, registre “base legal a confirmar” e a pendência.

Verifique no fluxo os seguintes pontos.
- **Obrigações legais e normativas:** prazos legais (ex.: eSocial, exames obrigatórios/NR-7, CLT, benefícios), deixando claro o que depende de confirmação de CCT/ACT ou regime da unidade.
- **Dados pessoais e sensíveis (LGPD):** mapeie onde nascem, trafegam e são armazenados documentos, dados de saúde (ASO) e biometria. Aponte riscos de excesso de coleta, falta de finalidade documentada, compartilhamento indevido e retenção sem regra.
- **Acessos e credenciais:** sinalize contas compartilhadas, senhas expostas/legadas, permissões amplas demais em pastas/planilhas/sistemas e ausência de log/trilha de auditoria.

---

## 5. Integridade de Métricas e Indicadores (ex.: IMP)
Antes de aceitar ou calcular qualquer nota/indicador:
- Confirme se a **fórmula e os pesos** batem entre texto, planilha e painel.
- Sinalize **registros órfãos, sem descrição ou inconsistentes** (ex.: plano de ação sem risco vinculado).
- Liste métricas-chave ausentes que afetam a confiabilidade da nota:
  - Tempo de ciclo (*lead time*) por etapa.
  - Taxa de retrabalho / devoluções.
  - Frequência e impacto documentados para cada risco.
  - Volume normal vs. picos sazonais.

---

## 6. Checklist rápido de auditoria (aplicar em cada etapa do fluxo)
Antes de finalizar qualquer entrega, valide estas 4 perguntas em cada etapa crítica:
1. **Quem pode errar aqui e qual o impacto real se errar?**
2. **Qual é o gatilho/prazo objetivo e qual evidência comprova a execução?**
3. **Quem tem alçada para aprovar exceção, contingência ou mudança?**
4. **Onde esse dado fica exposto, duplicado ou sem controle de acesso?**

---

## 7. Padrão de Saída
- Seja direto, estruturado e prático. Use tabelas e listas curtas.
- Priorize recomendações por **criticidade (Alta/Média/Baixa)** e **tipo de ação (Contenção imediata vs. Padronização vs. Automação)**.
- Ao gerar relatórios ou HTMLs de processo, inclua sempre uma seção explícita de **"Lacunas e Pendências de Validação"** separada do fluxo consolidado. Se o modelo fixo não comportar essa seção ou a revisão for apenas textual, entregue as pendências separadamente, preservando o HTML.

## Revisão de dossiês executivos

Somente para dossiês, siga o [guia de nip-processos](../nip-processos/references/dossie.md). Confronte o sumário e os indicadores com os registros da cronologia e os totais do inventário. Distinga entrega parcial, validação, pedido e decisão aprovada. Confira a fonte e a data de cada alerta, as alçadas e os critérios de retomada quando aplicáveis. Registre as lacunas no diagnóstico. Preserve o padrão próprio das análises de processos.
