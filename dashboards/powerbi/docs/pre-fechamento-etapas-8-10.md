# Power BI — Pré-fechamento das etapas 8, 9 e 10

Data: 11/12/2026. Estado: pré-homologação. O PBIX local não foi alterado nesta entrega.

## 8. Documentação técnica e executiva

Objetivo: transformar dados históricos e previsões de churn em indicadores gerenciais, priorização de retenção e simulação financeira. Projeto demonstrativo baseado no IBM Telco Customer Churn, não em dados de uma instituição financeira.

Fluxo: dados históricos → preparação e validação → modelo de regressão logística → exportação de probabilidades → Power Query → modelo semântico e medidas DAX → indicadores, risco e simulação. As bases histórica (7.043 clientes) e de teste preditivo (1.409 clientes, subconjunto da histórica) não devem ser somadas. O README principal documenta ROC-AUC final de 0,8481, sem nova execução de ML nesta entrega.

| Indicador | Cenário base |
|---|---:|
| Clientes históricos | 7.043 |
| Churn observado histórico | 1.869 (26,54%) |
| Clientes no teste preditivo | 1.409 |
| Alto risco | 194 (13,77%) |
| Médio risco | 339 (24,06%) |
| Baixo risco | 876 (62,17%) |
| Probabilidade média prevista | 26,47% |
| Receita mensal total do teste (unidades monetárias da base) | 90.931,90 |
| Receita mensal ponderada pelo risco | 27.577,30 |
| Receita mensal do grupo de alto risco | 15.645,20 |

Regras de risco do projeto: LOW abaixo de 30%; MEDIUM de 30% até menos de 60%; HIGH a partir de 60%. Prioridades MONITOR, ENGAGE e URGENT. Probabilidade não equivale a certeza de cancelamento.

### Dicionário funcional preliminar
- Clientes: universo histórico; identificador, atributos de perfil, contrato, serviços, cobrança e churn observado.
- RiscoRetencao / exportação churn_customer_intelligence_bi: resultados preditivos por cliente; customer_id, churn_probability, MonthlyCharges, TotalCharges, tenure e classificação de risco. Confirmar nomes e relacionamentos físicos no PBIX final.
- Taxa histórica: clientes com churn / clientes históricos no contexto.
- Probabilidade média: média das probabilidades válidas, em escala 0–1; não confundir com churn observado.
- Receita ponderada: soma da cobrança mensal multiplicada pela probabilidade individual (definição a confirmar no DAX).
- Custo da campanha: custo por cliente × quantidade de clientes-alvo.
- ROI simulado: (receita recuperada estimada − custo) / custo, quando definido. Não representa lucro efetivo, pois não inclui margem e outros custos.

### Exemplo de simulação (preliminar)
Custo unitário 15; público 194; efetividade hipotética 20%; horizonte 6 meses; custo total 2.910; recuperação estimada 13.044,84; ROI aritmético 348,28%. São valores ilustrativos em unidades monetárias, não receita realizada ou garantia. A efetividade não foi demonstrada por experimento. Confirmar fórmula de recuperação e consistência de filtros na etapa 5.

### Operação e manutenção
Abrir o PBIX com Power BI Desktop; conferir caminhos locais das fontes no Power Query; atualizar; validar contagens, tipos numéricos e relacionamentos; testar filtros e parâmetros; registrar versão, data e evidências. Não divulgar dados pessoais, credenciais ou caminhos sensíveis. Novos dados exigem validação de esquema, duplicidades, ausências, distribuição e qualidade do modelo.

## 9. Protocolo de homologação

Estado atual: BLOQUEADO para aprovação final. Etapa 4 reportada aprovada em 29 cenários pelo executor local. Etapa 5: 40/69 cenários recebidos, 1.200/2.070 valores (57,97% de cobertura, não taxa de aprovação). Restam 29 cenários e 870 valores. Os 40 cenários passaram na identidade aritmética do ROI quando aplicável; isso não valida o escopo dos filtros.

| Verificação | Critério de aceitação | Estado |
|---|---|---|
| Inventário DAX | 30 medidas mapeadas, expressão e contexto registrados | Pendente |
| Cobertura | 69 cenários e 2.070 resultados, sem duplicados ou ausentes | Parcial |
| Contagem por risco | Soma coerente com total quando escopos iguais; divergências justificadas | Revisar 25–28 |
| Probabilidade | Distinguir referência global de seleção, rotular corretamente | Revisar 25–33 |
| Público e custo | Mesmo escopo da recuperação, ou campanha global explicitamente rotulada | Revisar 15,16,18,19,20,24,26,27 |
| ROI | Custo positivo e benefício zero válido → −100%; custo zero ou contexto indefinido → em branco; sem regressões | Revalidar |
| Visual | Legibilidade, percentuais, moeda, contraste, filtros, títulos e estados vazios nas páginas finais | Etapa 6 pendente |
| Desempenho | Medir antes/depois com mesma máquina, filtros e cache comparável; justificar regressões | Etapa 7 pendente |
| Persistência | Backup SHA-256, salvar e reabrir, repetir verificações | Pendente |
| Evidências | Capturas finais, exportações, relatório de testes, hash do PBIX final | Pendente |
| Aprovação | Todas as pendências críticas encerradas e aceite registrado | BLOQUEADO |

Nos cenários 26–27, o ROI permanece 348,28% apesar de M19 em branco; nos cenários 35–36 o ROI fica em branco. Pode refletir escopos intencionalmente distintos. Não corrigir sem confirmar expressões e contrato de negócio. Usar tolerância numérica explícita (por exemplo, 1e-8 em razões e 0,01 em valores monetários), preservar BLANK e zero como estados diferentes.

Desempenho: registrar tempo de consulta DAX, renderização e outros tempos pelo Performance Analyzer, com pelo menos cinco repetições por interação relevante; reportar mediana e máximo, versão do Desktop, hardware e condições de cache. Meta proposta: sem regressão material sem justificativa e melhoria nos gargalos identificados; não afirmar ganhos sem medição. Alterar uma variável por vez, validar os números antes/depois.

Registro de aceite: versão do arquivo, commit, SHA-256, data, executor, evidências, número de testes aprovados/reprovados, exceções aceitas, responsável pela aprovação. Todos os campos permanecem pendentes até execução local. Nenhuma publicação ou release final autorizada por este documento.

## 10. Portfólio e apresentação

### Resumo profissional
Customer Churn Analytics & Prediction é um estudo de caso de BI e ciência de dados que combina análise histórica, modelo de propensão ao churn, priorização de retenção e simulação de custo e retorno. Demonstra Power BI, DAX, Power Query, Python, SQL, validação de modelos e rastreabilidade. O módulo financeiro está em pré-homologação.

### Roteiro de demonstração (3–5 minutos)
1. Apresentar problema: priorizar atendimento sem abordar todos os clientes igualmente.
2. Mostrar base histórica e taxa de 26,54%, esclarecendo o denominador.
3. Mostrar a base preditiva de 1.409 clientes e os 194 de alto risco.
4. Explicar regressão logística, holdout e ROC-AUC 0,8481 conforme documentação existente.
5. Demonstrar parâmetros de custo, efetividade e horizonte; explicar ROI como hipótese, não resultado realizado.
6. Mostrar controles de qualidade, tratamento de contextos vazios e protocolo de validação. Explicitar o estado da homologação.
7. Relacionar a metodologia a retenção de associados, engajamento e inteligência comercial de cooperativas, sem alegar uso de dados do Sicredi.

### Perguntas de entrevista
- Por que separar histórico e teste? Evita misturar denominadores e confundir ocorrência observada com estimativa.
- Por que regressão logística? O README registra maior ROC-AUC médio na validação cruzada entre três candidatos; também permite interpretar contribuições.
- Como garantir confiabilidade do BI? Conciliar totais com fontes, testar contexto de filtro, valores vazios, regressão e persistência.
- O ROI é garantido? Não. Depende da efetividade hipotética, custos e horizonte; exigiria experimento controlado para inferência causal.
- Como levar ao setor financeiro? Redefinir evento de churn, usar dados autorizados, verificar privacidade, equidade, qualidade, calibração e monitoramento; validar a ação comercial.

### Publicação final
Atualizar README principal com link a este documento, capturas reais das páginas finais e metodologia financeira; revisar licença e dados; anexar relatório de validação e benchmark; confirmar instruções de reprodução. Não publicar o PBIX revisado nem atribuir aprovação final enquanto as etapas 5–7 não forem encerradas.

## Fechamento condicionado
Etapa 8: documentação preliminar entregue, atualizar inventário DAX e telas finais. Etapa 9: protocolo entregue, execução e aceite pendentes. Etapa 10: narrativa e roteiro entregues, capturas finais e publicação pendentes. Próximo passo local: finalizar etapa 5, depois 6 e 7, incorporar evidências e somente então aprovar a versão final.
