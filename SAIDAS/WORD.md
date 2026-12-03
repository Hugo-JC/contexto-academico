# Saída Word/DOCX

Word é a saída editável padrão. A composição deve ser feita com estilos e propriedades do Word, não com formatação manual repetida.

## Configuração inicial

1. A4 e margens do perfil escolhido.
2. Fonte, cor e entrelinha do estilo `Normal`.
3. Estilos `Título 1`, `Título 2`, `Título 3`, `Legenda`, `Citação` e `Tabela`.
4. Cabeçalho/rodapé e paginação, omitidos na capa quando apropriado.
5. Quebras de secção para capa, pré-textuais, corpo e anexos quando necessário.

## Regras de composição

- Capa institucional em página exclusiva.
- Folha dos integrantes em página exclusiva; não a fundir com a capa.
- Título de nível 1 começa em página nova quando for parte principal.
- Títulos mantêm-se com o parágrafo seguinte.
- Linhas viúvas e órfãs devem ser evitadas.
- Não usar vários Enters para criar espaço.
- Tabelas mantêm cabeçalho repetido, linhas não divididas e tamanho legível.
- Atualizar índice, legendas, referências cruzadas e campos antes de exportar.

## Fluxo de produção

Conteúdo → arquitetura de páginas → estilos → tabelas/figuras → índice → revisão de paginação → revisão de impressão/PDF → entrega.

Se não houver ferramenta para gerar DOCX, entrega o conteúdo com marcações explícitas `[QUEBRA DE PÁGINA]`, `[TABELA 1]`, `[LEGENDA]` e um mapa de estilos; não finjas ter gerado um ficheiro Word.
