# Como utilizar o Contexto Académico

## Opção A — Gemini ou outro agente sem instalação

1. Abra o repositório no GitHub.
2. Descarregue ou anexe `CONTEXTO_PRINCIPAL.md`.
3. Para trabalhos complexos, anexe também os módulos relevantes e o briefing preenchido.
4. Diga ao agente que o conteúdo são instruções de contexto, não fontes do trabalho.
5. Forneça o enunciado e peça o modo de enquadramento.

Para obter um comportamento mais consistente, anexe nesta ordem:

1. `CONTEXTO_PRINCIPAL.md`;
2. `REGRAS_DE_IDIOMA.md`;
3. `REGRAS_DE_INVESTIGACAO.md`;
4. o módulo específico;
5. o briefing e os documentos do professor.

## Opção B — Colar um prompt de arranque

```text
Atua segundo o ficheiro CONTEXTO_PRINCIPAL.md anexado. O trabalho deve ser orientado para o país indicado no briefing. Não inventes fontes nem dados. Trabalha por etapas e não redijas o documento completo antes do enquadramento e do plano. Mantém português adequado ao utilizador, conteúdo rico e conciso, e Word como saída padrão.
```

## Modos

| Modo | Pedido típico | Saída |
|---|---|---|
| Enquadramento | “Analisa o enunciado” | resumo, lacunas, riscos |
| Planeamento | “Cria o plano” | objetivos, estrutura, tarefas |
| Investigação | “Monta a matriz de fontes” | fontes, evidência, pendências |
| Redação | “Escreve a secção 2” | secção contextualizada |
| Revisão | “Audita este texto” | problemas priorizados e correções |
| Formatação | “Prepara para Word” | estilos, variáveis, instruções |
| Apresentação | “Prepara a defesa” | slides/guião/perguntas |

## Primeiro teste recomendado

Envie o briefing e o enunciado com este pedido:

> **Modo: enquadramento.** Analisa o trabalho sem escrever o texto final. Confirma o país e a variante linguística, identifica o que o professor está a pedir, lista as informações em falta e propõe uma estrutura preliminar com a função de cada secção.

Depois:

> **Modo: planeamento.** Usa apenas os dados confirmados. Define objetivos, pergunta central, plano de pesquisa, matriz inicial de fontes e divisão do grupo.

## Como fornecer contexto humano

Inclua respostas próprias do grupo: o que foi observado em aula, que exemplo local foi discutido, que decisão técnica foi tomada, qual é a dificuldade sentida e como o aluno explicaria o conceito. Isto melhora a autoria real muito mais do que pedir “texto menos IA”.

## Limites importantes

- Um link para o repositório não garante que todos os agentes consigam navegar por todos os ficheiros; anexe o ficheiro principal quando possível.
- O agente pode não ter acesso a fontes pagas ou páginas dinâmicas.
- Todas as fontes e números devem ser verificados pelo grupo.
- As regras do professor vencem as predefinições deste projeto.
