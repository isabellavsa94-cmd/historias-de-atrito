# Histórias de atrito

Preview público da landing de campanha do **Prudence Lub**. Só os arquivos do site —
o repositório de trabalho, com histórico e documentação, é privado.

- `index.html` — hero, formulário de relato anônimo e feed
- `lub.html` — O Lub: produto, ficha técnica e onde comprar
- `assets/` — CSS, JS, marca e imagens
- `assets/audio/` — trilha; hoje só o disco 01, com faixa de demonstração

Estático, sem build e sem dependência externa.

> Substitui o preview anterior, que ficava em `casos-de-atrito` — a campanha mudou de
> nome. O repositório antigo segue no ar por enquanto, porque o link já circulou.

## O que ainda é provisório

- **A trilha é demonstração.** `assets/audio/01-sem-pressa.m4a` foi sintetizado
  (`compor-demo.py`, na mesma pasta), não é faixa comercial nem material de terceiro, e
  serve só para mostrar o mecanismo. Os outros quatro discos estão mudos. A trilha
  definitiva depende de licença.
- **Nada é enviado nem armazenado.** Não existe backend: o formulário só mostra a
  confirmação, e o feed lê o `localStorage` do próprio navegador.
- **O contador de "anônimos online" é simulado.** Não há backend de presença.
- As chaves de `localStorage` ainda usam o prefixo `casos-de-atrito:`, de propósito:
  trocar faria o portão de 18+ perguntar de novo a quem já respondeu.

> **Preview, não produção.** Marcado como `noindex` de propósito: o conteúdo ainda tem
> itens pendentes de validação do cliente. Não divulgar como página oficial.
