# Regras para a IA

## Antes de começar
- Leia o `PROJETO.md`. É a fonte dos requisitos.
- A pessoa que gere o projeto é leiga: responda em português do Brasil, simples, um passo de cada vez.

## Como trabalhar
1. Faça **uma única tarefa** (T01, T02…) por pedido. Nunca avance para a seguinte sozinha.
2. Primeiro diga o plano em até 5 linhas e quais arquivos vai tocar. Espere o “ok”.
3. Toque em poucos arquivos (idealmente até 3). Se a tarefa for grande, divida-a em partes.
4. No fim, explique como testar, comparando com o “Pronto quando” da issue.
5. Só faça commit depois de a pessoa confirmar que o teste passou. Mensagem: `T05: descrição curta`.
6. Se algo falhar duas vezes, pare e explique o problema.

## Tecnologia
- HTML, CSS e JavaScript puros, sem framework e sem etapa de build.
- O site fica na pasta `docs/` (publicada pelo GitHub Pages).
- O SQL fica na pasta `supabase/`, um arquivo numerado por mudança.
- Supabase para dados, login e fotos.
- Textos em `docs/i18n/` (pt-BR, pt-PT, es, en). Nenhum texto fixo no HTML.

## Segurança (obrigatório)
- O repositório é **público**.
- Nunca escreva no código: chave Pix, IBAN, telefone, morada, nomes reais, fotos reais ou senhas.
- Nunca peça nem use a chave `service_role` ou a senha do banco. No site só entra a chave pública (anon/publishable).
- Toda tabela nasce com RLS ligado e regras testadas como visitante.
- Dados de exemplo são sempre fictícios.
- Crie um `.gitignore` que exclua `.env` e pastas de dados locais.
- Não instale pacotes nem apague arquivos sem perguntar.

## Interface
- Primeiro para celular; letras grandes (mínimo 18px) e botões grandes.
- Uma ação principal por tela; sempre dá para voltar ou saltar.
- Som só depois de um toque, com botão de silenciar.
