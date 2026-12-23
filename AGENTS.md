# AGENTS.md

Orientações especializadas para agentes de IA trabalhando com este repositório de conteúdo.

## Contexto do Projeto

Este é o repositório de **conteúdo** do Python Labs (Caramelo Tech):

- **Conteúdo publicado:** só o que está em `notes/`, Markdown puro em português brasileiro, sem frontmatter
- **Publicação:** o repositório hub [labs](https://github.com/caramelotech/labs) busca as notas daqui e publica em `https://caramelotech.com.br/labs/python/`
- **Sem build de site:** não há dependências Node - apenas Markdown e exemplos Python em `examples/`
- **Seções:** ver "Seções de conteúdo" abaixo

Veja o [README.md](README.md) para a visão geral do repositório.

## Seções de conteúdo

Cada pasta em `notes/` é uma seção do site, com um escopo próprio. Use o escopo para decidir onde uma nota nova entra. A ideia é não manter uma lista de tópicos por pasta aqui nem no `index.md` - ao adicionar conteúdo dentro de um escopo já descrito, esses arquivos não precisam mudar.

- **`fundamentos/`** - primeiros passos com Python: instalar e configurar o ambiente (Python, ambientes virtuais, gerenciador de pacotes), entender o que é a linguagem e escrever os primeiros programas (sintaxe, tipos, funções, controle de fluxo, módulos). Para quem nunca programou em Python.
- **`python/`** - a linguagem a fundo: estruturas de dados, orientação a objetos, exceções, type hints, iteradores e geradores, decorators, concorrência com threads/processos/asyncio e biblioteca padrão. Para quem já escreve programas básicos e quer ir além do essencial.
- **`pratica/`** - exercícios (`01-exercicios.md`) e projetos (`02-projetos.md`) para aplicar o conteúdo do lab.
- **`roadmap.md`** (nota solta) - trilha de estudos de Python, do primeiro programa à produção. É um guia de percurso, mantido à parte e independente da cobertura atual das notas.
- **`recursos.md`** (nota solta) - materiais externos para aprofundar (livros, cursos, documentação, comunidades).

Seção futura prevista no roadmap (criar quando houver material para 2-3 notas): `backend/` (APIs com FastAPI e Django, banco de dados com SQLAlchemy, testes com pytest, observabilidade e deploy). Análise e engenharia de dados ficam no `data-labs`.

## Tarefas Comuns

### Adicionar uma nova nota

1. **Escolha a pasta pelo escopo:** consulte "Seções de conteúdo" e pegue a pasta cujo escopo cobre o tema. Se nenhuma cobre e há material para 2-3 notas relacionadas, avalie uma pasta nova (ver "Criar nova seção de tema").
2. **Nomeie com prefixo numérico** para controlar a ordem na barra lateral: se a pasta já tem `02-*.md`, crie `03-nome-do-topico.md`
3. **Primeira linha = título:** comece o arquivo com `# Título da Nota` - o site usa esse H1 como título da página
4. **Sem frontmatter:** escreva direto o Markdown

Exemplo de nota nova (`notes/fundamentos/NN-sintaxe.md`):

```markdown
# Sintaxe Básica

## Introdução

Conteúdo aqui...
```

### Criar nova seção de tema

1. Crie a subpasta em `notes/nova-secao/` (nome em minúsculas) com ao menos uma nota
2. Adicione a seção em `sidebar.json`:
   ```json
   { "label": "Título da Seção", "directory": "nova-secao" }
   ```
3. Descreva o escopo da nova pasta em "Seções de conteúdo", no `notes/index.md` e na tabela "Conteúdo" do `README.md`

### Adicionar um exemplo de código

1. Crie uma pasta em `examples/` com prefixo numérico: `examples/NN-nome-do-conceito/`, com o próximo número livre
2. Coloque o código em `main.py` (executável com `python main.py`) e um `README.md` explicando objetivo, como executar e saída esperada
3. Use só a biblioteca padrão, em Python 3.12 ou maior. Se o exemplo for sobre uma dependência, declare-a em `requirements.txt` ou `pyproject.toml` da pasta
4. Garanta que o código passa em `ruff format --check` e `ruff check`

## Regras de Conteúdo

- Use **hífens (-)**, não travessões (—)
- NÃO use `---` para separar seções (apenas para notas/atribuições no final do arquivo)
- Apenas um `# H1` por arquivo, na primeira linha
- Imagens ficam junto das notas e são referenciadas com caminho relativo em sintaxe Markdown: `![descrição](./assets/img.png)` - nunca `<img>` HTML nem caminho absoluto
- Links para outras notas do site: caminho completo `/labs/python/<pasta>/<arquivo-sem-.md>/`, com o prefixo numérico (ex: `/labs/python/python/06-decorators/`)
- Blocos de código Python usam a linguagem `python` e seguem a PEP 8 (4 espaços de indentação), como o `ruff format` deixaria

## Publicação

- Push em `main` alterando `notes/` ou `sidebar.json` dispara o workflow `notify-hub.yml`, que aciona o rebuild do site no hub
- Para validar como a nota fica no site, clone o hub ao lado deste repositório e rode nele: `npm install && npm run fetch:local && npm run build`

## Git Conventions

- **NUNCA** fazer `git commit` ou `git push` automaticamente
- Apenas executar comandos git quando explicitamente solicitado pelo usuário
- Comunicar claramente o que será commitado antes de executar
