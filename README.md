# SP Suporte

Site estático em HTML, CSS e JavaScript, sem dependências nem compilação. Um único projeto no Vercel serve dois domínios:

- https://www.spsuporte.pt (principal): versão de Portugal, em `pt/`
- https://www.spsuporte.com.br: versão do Brasil, em `br/`

O `vercel.json` escolhe a pasta pelo domínio do pedido. Qualquer outro domínio (incluindo as pré-visualizações `*.vercel.app`) mostra a versão de Portugal. Os endereços `/pt/...` e `/br/...` redirecionam para o domínio certo.

## Estrutura
- `pt/` e `br/`: `index.html`, `privacidade.html`, `robots.txt` e `sitemap.xml` de cada país
- `404.html`: página de erro, comum aos dois domínios
- `styles.css` e `main.js`: estilos e comportamento partilhados. O `main.js` lê o idioma e o número de WhatsApp dos atributos `lang` e `data-whatsapp` do `<html>`
- `assets/`: capturas dos projetos, imagem de partilha, ícones e a fonte Manrope (licença SIL OFL em `assets/fonts/LICENSE.txt`)
- `vercel.json`: encaminhamento por domínio e cabeçalhos de segurança

Os ficheiros partilhados ficam na raiz: no Vercel, um ficheiro que exista no caminho pedido é servido antes das regras `rewrites`, por isso as páginas de cada país não podem estar na raiz.

## Testar localmente
Os caminhos começam em `/`, por isso o site tem de ser servido a partir de um servidor local:

```
npx serve .
```

Abra `/pt/` ou `/br/`. O encaminhamento por domínio só funciona depois de publicado no Vercel.

## Contacto
O formulário abre o WhatsApp com a mensagem preenchida: +351 964 848 813 no site de Portugal e +55 21 98286-0078 no do Brasil. O visitante precisa de confirmar o envio no WhatsApp; o site não guarda os pedidos.

## Estatísticas (Google Analytics)
Cada domínio tem o seu contêiner do Google Tag Manager, com a tag do GA4 configurada lá dentro: `GTM-NWPFPCKZ` (spsuporte.pt → `G-S42067NMSJ`) e `GTM-5T9JWVBZ` (spsuporte.com.br → `G-E0J0WT3MS8`). Os IDs estão em `main.js` (`GTM_ID`).

O GTM só é carregado depois de o visitante aceitar o aviso de cookies; a escolha fica no `localStorage` (`sp-cookies`) e pode ser mudada em «Preferências de cookies», no rodapé. Em `localhost` e nas pré-visualizações da Vercel não é carregado. Se uma tag nova no GTM precisar de outro domínio da Google, acrescente-o ao `Content-Security-Policy` do `vercel.json`.

## Alterações frequentes
- Ao alterar o conteúdo, faça a mesma alteração em `pt/` e `br/` e atualize `lastmod` no `sitemap.xml` de cada pasta.
- Ao adicionar um script, estilo, imagem ou ligação de outro domínio carregada pela página, atualize a política `Content-Security-Policy` em `vercel.json`.
- Se começar a usar cookies ou ferramentas de análise, atualize `privacidade.html`.
