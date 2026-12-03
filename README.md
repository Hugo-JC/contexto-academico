# Contexto Académico

> Um contexto operacional, modular e multiplataforma para ajudar estudantes a planear, investigar, escrever, formatar e rever documentos escolares e técnicos.

[![Licença CC BY-NC-SA 4.0](https://img.shields.io/badge/licen%C3%A7a-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![Idioma](https://img.shields.io/badge/idioma-portugu%C3%AAs%20adapt%C3%A1vel-7b61ff.svg)](REGRAS_DE_IDIOMA.md)
[![Sa%C3%ADda padr%C3%A3o](https://img.shields.io/badge/sa%C3%ADda-Word%20%2F%20DOCX-2b579a.svg)](SAIDAS/WORD.md)

## O que é

O **Contexto Académico** não é um gerador de trabalhos pronto a entregar. É uma camada de contexto para agentes de IA que orienta um processo completo: compreender o enunciado, perguntar o que falta, investigar com prioridade nacional, construir uma estrutura, redigir com linguagem adequada, manter consistência visual e fazer uma revisão que o aluno consegue explicar.

Foi pensado principalmente para o ensino médio/secundário em Angola, mas é adaptável a estudantes do Brasil, de Portugal e de outros países de língua portuguesa. Também inclui regras específicas para relatórios e projetos de engenharia.

## Começar em dois minutos

1. Abra [`CONTEXTO_PRINCIPAL.md`](CONTEXTO_PRINCIPAL.md).
2. Anexe esse ficheiro ao Gemini ou a outro agente, ou copie o seu conteúdo para o contexto inicial.
3. Preencha [`MODELOS/BRIEFING_DO_TRABALHO.md`](MODELOS/BRIEFING_DO_TRABALHO.md).
4. Envie primeiro o enunciado e peça **modo: enquadramento**.
5. Só depois avance para planeamento, investigação, redação e revisão.

Prompt inicial recomendado:

> Usa o `CONTEXTO_PRINCIPAL.md` como manual de trabalho. Vou fornecer um briefing e o enunciado. Não redijas o documento completo ainda: começa por identificar o país, o nível, os critérios, as lacunas e uma estrutura proposta.

## Princípios

- As instruções do professor têm prioridade.
- A investigação depende do país e do tipo de afirmação.
- Fontes nacionais são priorizadas em temas nacionais; fontes internacionais complementam.
- Conteúdo rico não significa texto longo: cada parágrafo deve cumprir uma função.
- A naturalidade vem de contexto real, compreensão e revisão, não de erros artificiais.
- A IA não inventa fontes, dados, experiências, resultados ou participação dos alunos.
- Word é a saída editável por defeito; PDF é uma opção de entrega.
- O documento final deve ser defensável oralmente pelo grupo.

## Mapa do repositório

| Caminho | Função |
|---|---|
| `CONTEXTO_PRINCIPAL.md` | Manual curto para anexar a uma IA |
| `COMO_UTILIZAR.md` | Fluxo de utilização e prompts |
| `REGRAS_DE_INVESTIGACAO.md` | País, fontes, evidência e citações |
| `REGRAS_DE_ESCRITA.md` | Riqueza, concisão e naturalidade |
| `FORMATACAO/` | Variáveis e perfis visuais para Word |
| `MODULOS/` | Procedimentos especializados |
| `MODELOS/` | Formulários e checklists reutilizáveis |
| `EXEMPLOS/` | Demonstrações de fluxo |
| `SAIDAS/` | Orientações para Word, PDF, Docs, Markdown e LaTeX |

## Estado do projeto

Versão inicial funcional: contexto modular, orientado para utilização imediata e para evolução através de testes reais. As regras devem ser ajustadas quando uma escola, professor ou instituição fornecer normas próprias.

## Licença

O texto é disponibilizado sob [CC BY-NC-SA 4.0](LICENSE): podes adaptar e partilhar com atribuição, sem uso comercial, mantendo a mesma licença.
