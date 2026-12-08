# Notas técnicas

Este arquivo alimenta a tela "Notas técnicas" do aplicativo.
Tudo o que estiver ANTES da primeira linha que começa com "## " é ignorado
(inclusive estas instruções), então pode deixá-las aqui.

Como escrever uma nota:

    ## NT 2025.002 - Reforma Tributária (IBS/CBS)
    Data: 01/10/2025
    Link: https://www.nfe.fazenda.gov.br/
    Sistema: NF-e / NFC-e
    Impacto: Alto

    Texto livre da nota. Aceita **negrito**, *itálico*, listas com "-"
    e links como [este](https://www.emcsistemas.com.br).

Regras:
- Cada nota começa com "## " no início da linha, seguido do título.
- As linhas logo abaixo do título, até a primeira linha em branco, são campos
  no formato "Campo: valor". Todos são opcionais.
  - Data: dd/mm/aaaa. Ordena a lista, a mais recente primeiro.
  - Link: vira o botão "Abrir nota".
  - Qualquer outro campo (Sistema, Impacto, Vigência...) aparece como etiqueta.
- Depois da linha em branco vem o texto da nota.
- Salve o arquivo em UTF-8 (o padrão do Bloco de Notas e do VS Code).

Escreva as notas abaixo desta linha, sem os 4 espaços do exemplo.

## TESTE - 🔴 NT 2026.005 v1.00 – NF-e (modelo 55), NFC-e (modelo 65): Reforma Tributária do Consumo – Simples Nacional (atualizações na NF-e e NFC-e)
Data: 19/11/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=HInG7WD5Sj8=
Impacto: Afeta
Homologação: Até 26/10/2026 (campos/grupos/regras do Simples Nacional)
Produção: 16/11/2026 (já vigente)

**Resumo:** NT cria campos e grupos para contribuintes do Simples Nacional na NF-e/NFC-e no contexto da Reforma Tributária (tpRegimeIBSCBS, cAtivSN, gTribSN/gIBSSN/gCBSSN e totais), com 4 novas regras de rejeição, e um evento fiscal (412140) gerado automaticamente pelo Fisco com implementação futura sem data definida. A produção dos campos/regras já entrou em vigor em 16/11/2026, antes da data de hoje.

**O que afeta a EMC:**

- **C21a (tpRegimeIBSCBS)** – NF-e, NFC-e, Cadastro (CRT). Ação: incluir C21a na emissão conforme CRT e situação de opção/pendência pelo regime regular do IBS/CBS
- **I17d (cAtivSN)** – NF-e, NFC-e, Cadastro de produtos. Ação: incluir campo por item e permitir seleção do código de atividade SN
- **Grupo UB (UB115a gTribSN; UB115b gIBSSN com UB115c pIBSSN/UB115d vIBSSN; UB115e gCBSSN com UB115f pCBSSN/UB115g vCBSSN)** – NF-e, NFC-e, Posto (exceção monofásico). Ação: implementar matriz de preenchimento por regime/CRT/tpRegimeIBSCBS; tratar exceção CST 620 (gIBSCBSMono, sem gTribSN) e MEI (sem grupo IBSCBS)
- **Totalizadores W59h (gTribSN), W59i (vIBSSN), W59j (vCBSSN)** – NF-e, NFC-e. Ação: somar vIBSSN/vCBSSN dos itens nos totais W59i/W59j e validar consistência item-total antes de transmitir, sob risco das rejeições 1275, 1276, 1277, 1284
- **Devolução/crédito/débito (finNFe=4; finNFe=5 tpNFCredito=03/06; finNFe=6 tpNFDebito=09)** – NF-e (devolução, notas de débito/crédito). Ação: copiar grupo IBSCBS/gTribSN do item da nota referenciada ao gerar devolução/crédito/débito por recusa, sem recalcular

**Para verificar:**

- **Evento 412140 (Tributação do Simples Nacional, tpAutor=5)** – confirmar se a EMC precisa consultar/exibir esse evento gerado automaticamente pelo Fisco em alguma tela; não há emissão pela EMC (autor é sempre o Fisco); implementação futura, sem data definida

## 🔴 NT 2025.002 v1.60 – NF-e (modelo 55), NFC-e (modelo 65): Nota técnica de adequação dos leiautes da NF-e e da NFC-e para inclusão dos campos e das regras de validação referentes à Reforma Tributária do Consumo - RTC
Data: 08/12/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=t%20PfSKHC1jQ=
Impacto: Afeta
Homologação: 07/12/2026 (lote 1) | 22/02/2027 (lote 2) | 29/03/2027 (lote 3)
Produção: 14/12/2026 (lote 1) | 22/03/2027 (lote 2) | 26/04/2027 (lote 3)

**Resumo:** Versão salta de 1.53 direto para 1.60 (não existem 1.54-1.59) e traz ajustes profundos no leiaute de IBS/CBS/IS: novo tipo de nota de débito, migração do grupo de antecipação de pagamento do cabeçalho para o item, novos grupos para bens de capital usados/produtor rural/ZFM/transição art.408, e dezenas de regras de validação criadas, alteradas ou removidas, distribuídas em 3 lotes de implantação (12/2026, 03/2027 e 04/2027). Os eventos da RTC e as alterações do DANFE foram removidos desta NT e passaram para NTs específicas (2026.011 e 2026.010, ambas já publicadas e analisadas nesta mesma leva).

**O que afeta a EMC:**

- **B25.1 (tpNFDebito=09)** – NF-e. Ação: incluir a opção 09-Retorno por recusa parcial na entrega no cadastro/emissão de Nota de Débito e tratar a RV B25.1-30
- **Antecipação de pagamento (BC → VD01/VD02)** – NF-e. Ação: mover a lógica de referenciamento de antecipação de pagamento do cabeçalho (BC, agora rejeitado por BC01-10) para o item
- **W35 (vBCIBSCBS)** – NF-e, NFC-e. Ação: não exigir mais vBCIBSCBS (RV W35-10 removida)
- **I17c/UB16a (indBemMovelUsado=2,3; gRedBC)** – NF-e. Ação: adequar emissão para bens de capital usados (autopeças/veículos usados)
- **VC01/VC04 (DFeReferenciado; indRefPerda)** – NF-e, EMC Fiscal. Ação: permitir múltiplas referências e indRefPerda nas notas de perda em estoque
- **C23/E21 (gIdentificacaoAdicional)** – NF-e. Ação: avaliar necessidade de CPF/CNPJ adicional para emitente/destinatário (produtor rural com múltiplos CPF/CNPJ)
- **C26 (gContranotaPR)** – NF-e. Ação: avaliar se atende produtor rural emissor de contranota
- **LC01 (identProd)** – NF-e. Ação: para autopeças/veículos usados, avaliar inclusão da identificação do produto (RENAVAM etc.)
- **E20 (cCIBObra)** – NF-e. Ação: avaliar impacto para clientes de obras/construção (Cadastro Imobiliário Brasileiro de Obras)
- **I07 (nDPI)** – NF-e, Posto/ZFM. Ação: implementar o Demonstrativo de Produto Internado para clientes que internam produtos da ZFM/ALC
- **UB56a (indTransicao408)** – NF-e, EMC Fiscal. Ação: implementar a regra de transição do art.408 da LC214/25 (permite pCBS=0 se já tributado por PIS/COFINS)
- **UB118a (gEstornoCred/dPerda)** – NF-e, EMC Fiscal. Ação: exigir dPerda no cadastro/emissão de Nota de Débito de perda em estoque
- **UB122a (xDecPag)** – NF-e, EMC Fiscal. Ação: incluir texto fixo de Declaração de Pagamento ao Fornecedor quando aplicável ao crédito presumido
- **RVs diversas (lista extensa, ver NT)** – NF-e, NFC-e, EMC Fiscal. Ação: repassar a lista completa de RVs de IBS/CBS/IS criadas/alteradas/removidas, por lote, ao time de validação de schema

**Não afeta:** Eventos RTC removidos (tratados na NT 2026.011) e alterações do DANFE (tratadas na NT 2026.010).

## 🔴 NT 2026.011 v1.00 – NF-e (modelo 55), NFC-e (modelo 65, eventos 211150/211154/211158): Divulga os eventos da Reforma Tributária do Consumo para NF-e/NFC-e
Data: 08/12/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=lCYgbVn2A/A=
Impacto: Afeta
Homologação: 11/01/2027 (lote 1) | 08/03/2027 (lote 2)
Produção: 18/01/2027 (lote 1) | 05/04/2027 (lote 2)

**Resumo:** NT nova que consolida e substitui a parte de eventos da NT 2025.002: 32 eventos de NF-e para apuração assistida de IBS/CBS/IS (crédito presumido, crédito de combustível, perda/perecimento em trânsito, pagamento antecipado, imobilização de item, importação ZFM/ALC, sucessão empresarial, desembaraço fiscal em área incentivada). Registro tempestivo a partir de jan/2026 é condição para a dispensa de recolhimento de IBS/CBS (art.348 §1º EC132/2023) no período de testes de 2026.

**O que afeta a EMC:**

- **112110/211110/211114/211118 (Crédito Presumido)** – Módulo NF-e, EMC Fiscal. Ação: implementar os 4 eventos vinculados ao cadastro cCredPres, com xDecPag quando exigido
- **112130/211124 (Perecimento/perda/roubo/furto em trânsito)** – Módulo NF-e, EMC Fiscal, Oficina/Logística. Ação: implementar os dois eventos (frete CIF/FOB) com controle de estoque/estorno de crédito
- **112140/112150/112160/211134 (Pagamento antecipado / previsão de entrega)** – Módulo NF-e, EMC Fiscal, Financeiro. Ação: adequar o fluxo de vendas com pagamento antecipado (fornecimento não realizado, atualização de previsão de entrega, aceite de nota de débito 09)
- **211128/211130 (Aceite débito/crédito e Imobilização de Item)** – Módulo NF-e, EMC Fiscal, Ativo Imobilizado. Ação: implementar aceite/recusa de valores em Nota de Crédito e o evento de imobilização de item no ativo
- **211140/211144 (Crédito de Combustível – Posto)** – Posto, EMC Fiscal. Ação: implementar apropriação/estorno de crédito de combustível monofásico; vIBS só >0 a partir de 2029
- **211150/211154/211158 (Crédito dependente de atividade do adquirente)** – Módulo NF-e, Frente de Loja/NFC-e, EMC Fiscal. Ação: implementar também no fluxo de NFC-e (únicos eventos válidos tanto para NF-e quanto NFC-e, art.57,I)
- **110001 (Cancelamento de Evento genérico)** – Módulo NF-e. Ação: implementar suporte ao cancelamento genérico para os eventos adotados pela EMC

**Para verificar:**

- **112120/211122/211170/412120/412130/212110/212120 (ZFM/ALC, devolução pré-2027, sucessão empresarial)** – confirmar se há clientes em ALC/ZFM ou em processo de sucessão empresarial; se sim, tratar como AFETA

**Não afeta:** 211180/412150/412154 (Consórcio público / Desembaraço fiscal ZFM-ALC) não se aplicam ao perfil de clientes EMC (varejo/posto/MG-GO); a infraestrutura de roteamento SVRS/Ambiente Nacional é detalhe técnico, não altera regra de negócio.

## 🔴 NT 2026.010 v1.10 – NF-e (modelo 55) - DANFE: Divulga modelo do Danfe (modelo 55) para RTC
Data: 08/12/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=bKlqICSxX2g=
Impacto: Afeta
Produção: Até 01/2027

**Resumo:** A v1.10 (anterior 1.00, de 10/2026) acrescenta campo para preservar o preço unitário final anunciado ao adquirente e regras transitórias (itens 4.6-4.13) para impressão dos valores comerciais (unitário/total, frete, seguro, desconto, outras despesas) já incluindo IBS/CBS/IS, reconciliados com vNFTot. Não altera o XML autorizado, apenas a representação impressa/PDF.

**O que afeta a EMC:**

- **4.8-4.13 (vUnCom/vProd/vFrete/vSeg/vDesc/vOutro/vNFTot na impressão)** – Módulo NF-e (DANFE), Frente de Loja (por analogia ao DANFCE). Ação: ajustar a impressão do DANFE para calcular/exibir valores comerciais de gôndola já com IBS/CBS/IS, reconciliando com vNFTot
- **1.1 (campo para preço unitário final, tag a definir)** – Módulo NF-e (DANFE). Ação: monitorar NT futura com a tag definitiva

## 🔴 NT 2026.008 v1.02 – NF-e (modelo 55), NFC-e (modelo 65): Divulga a criação de campos para o valor líquido do produto
Data: 08/12/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=rOcNQUi7Alw=
Impacto: Afeta
Produção: 14/12/2026 (regra geral) | 01/03/2027 (NB01-30) | Implementação Futura (VB01-10/20)

**Resumo:** Delta puramente de cronograma: a produção dos campos vUnComLiq/vProdLiq/vProdLiqTot e do grupo ICMS Previsto (NB01/vICMSPrevisto) passa a 14/12/2026. Sem novos campos/regras nesta versão.

**O que afeta a EMC:**

- **vUnComLiq (I11b), vProdLiq (I11c), vProdLiqTot (W01a), vICMSPrevisto (NB02)** – Módulo NF-e, Frente de Loja/PDV, EMC Fiscal. Ação: confirmar prontidão para produção em 14/12/2026 dos campos de valor líquido do produto e ICMS Previsto no Pagamento Antecipado, sob risco das rejeições I11c-20, W01a-10, W01a-20, NB01-10, NB01-20

## 🟡 NT 2026.006 v1.02 – NF-e (modelo 55), NFC-e (modelo 65): Divulga especificação técnica para vinculação entre NF-e e transação financeira sujeita ao split payment
Data: 08/12/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=G/xTZsy3NEA=
Impacto: Verificar
Produção: 14/12/2026

**Resumo:** Delta puramente de cronograma: a produção do grupo YC (split payment) e do evento 110300 passa para 14/12/2026. Sem obrigatoriedade de uso em 2026 — split payment efetivo só em 2027.

**Para verificar:**

- **gPgtoVinc (YC01), evento 110300** – Módulo NF-e, Frente de Loja/PDV. Confirmar disponibilização do grupo YC/evento 110300 como opcionais a partir de 14/12/2026 e acompanhar o cronograma de ativação do split payment efetivo em 2027

## 🔴 NT 2026.005 v1.01 – NF-e (modelo 55), NFC-e (modelo 65): Atualizações para o Simples Nacional na NF-e e NFC-e
Data: 08/12/2026
Link: https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=zSgnErINMF8=
Impacto: Afeta
Produção: 14/12/2026 (campos) | Implementação Futura (evento 412140)

**Nova versão:** Produção alterada de 16/11/2026 (já vigente) para 14/12/2026 para os campos de Simples Nacional (tpRegimeIBSCBS/C21a, cAtivSN/I17d, gTribSN/UB115a/W59h). Conteúdo técnico idêntico à v1.00 já publicada; risco das rejeições 1275, 1276, 1277, 1284 nos totais W59i/W59j permanece. Evento 412140 continua em Implementação Futura, sem data definida.
