# Consultor Claro — Tabela oficial

Este repositório guarda a tabela oficial usada pelo app **Consultor Claro**
(versão de equipe) e o painel de administração.

- `tabela.json` — planos, preços, benefícios, título e campanha.
- `index.html` — painel do administrador.

## Painel

**https://pedrohdev07.github.io/consultor-claro-tabela/**

O painel só publica com um token fino do GitHub que tenha permissão
`Contents: Read and write` **somente neste repositório**. O token fica
salvo apenas no navegador de quem usa o painel.

O app do vendedor busca o `tabela.json` ao abrir ou reabrir com internet e
guarda a última versão válida para funcionar offline.

## Regras da tabela

- 1 a 8 planos.
- Nome do plano: 2 a 60 caracteres.
- Preço maior que zero.
- Selo: até 28 caracteres (pode ficar vazio).
- 1 a 10 benefícios por plano.
- Título: até 60 caracteres.
- Campanha: até 360 caracteres.

## Segurança

- Nunca coloque o token neste repositório.
- O `tabela.json` é público: preços não são segredo.
- Se o token vencer ou vazar, gere outro no GitHub e remova o antigo.
- Este repositório não contém o APK nem a chave de assinatura.

## Aviso

Ferramenta de apoio à venda do consultor. Não é um aplicativo oficial da
Claro.
