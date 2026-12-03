# Contexto Académico

> Contexto operacional para criar, investigar, escrever, formatar e rever documentos escolares e técnicos com IA.

O **Contexto Académico** apoia sobretudo alunos do ensino médio/secundário em Angola, mas adapta-se ao Brasil, Portugal e outros contextos de língua portuguesa. Inclui um sistema editorial explícito para que o documento não seja apenas correto: deve ser legível, respirado, consistente e fácil de defender.

## O que foi melhorado na versão 0.2

- separação obrigatória entre capa institucional e folha dos integrantes;
- arquitetura de páginas pré-textuais;
- espaçamento vertical com variáveis e propriedades do Word;
- regras contra títulos colados ao conteúdo, linhas órfãs e uso de Enters para paginação;
- módulo dedicado a tabelas e figuras;
- tabelas com cabeçalhos, unidades, fontes, alinhamento e repetição de cabeçalho;
- checklist visual mais exigente;
- instruções Word mais operacionais.

## Começar

1. Anexa [`CONTEXTO_PRINCIPAL.md`](CONTEXTO_PRINCIPAL.md) ao agente.
2. Para documentos com apresentação visual, anexa também [`FORMATACAO/ESTRUTURA_DOCUMENTO.md`](FORMATACAO/ESTRUTURA_DOCUMENTO.md) e [`FORMATACAO/VARIAVEIS_TIPOGRAFICAS.yaml`](FORMATACAO/VARIAVEIS_TIPOGRAFICAS.yaml).
3. Para tabelas, anexa [`MODULOS/TABELAS_E_FIGURAS.md`](MODULOS/TABELAS_E_FIGURAS.md).
4. Preenche [`MODELOS/BRIEFING_DO_TRABALHO.md`](MODELOS/BRIEFING_DO_TRABALHO.md).
5. Pede primeiro **modo: enquadramento** e depois **modo: planeamento**.

## Princípio editorial central

> Um documento escolar deve ter uma arquitetura visível: capa limpa, identificação separada, conteúdo com hierarquia, espaço suficiente entre blocos e tabelas que ajudam a pensar — não apenas tabelas que ocupam espaço.

## Regras de prioridade

As instruções do professor vencem as predefinições do repositório. Fontes devem ser pesquisadas e verificadas separadamente. A escrita natural vem de contexto real, compreensão e revisão, não de erros artificiais.

## Mapa

- [`CONTEXTO_PRINCIPAL.md`](CONTEXTO_PRINCIPAL.md) — protocolo de comportamento;
- [`FORMATACAO/ESTRUTURA_DOCUMENTO.md`](FORMATACAO/ESTRUTURA_DOCUMENTO.md) — sequência física e ritmo;
- [`FORMATACAO/VARIAVEIS_TIPOGRAFICAS.yaml`](FORMATACAO/VARIAVEIS_TIPOGRAFICAS.yaml) — sistema visual;
- [`MODULOS/TABELAS_E_FIGURAS.md`](MODULOS/TABELAS_E_FIGURAS.md) — composição de tabelas;
- [`SAIDAS/WORD.md`](SAIDAS/WORD.md) — aplicação no Word;
- [`MODELOS/CHECKLIST_FINAL.md`](MODELOS/CHECKLIST_FINAL.md) — auditoria.
