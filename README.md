# Projeto JPanos — Radius Clínica de Imagem

Pasta do projeto de site + agendamento online + painel da recepção da Radius.

- **Origem do design:** Claude Design — projeto `f2cd353c-a3e0-40f2-8693-71f0cfbd3ab3`, arquivo `Radius Site.dc.html` (+ `image-slot.js`, `support.js`).
- **Brief completo:** ver `brief-produto.md` (seções 9 = imagens, 10 = design tokens).
- **Tarefa atual (2026-12-08):** importar `Radius Site.dc.html` e corrigir as imagens conforme a seção 9 do brief.

## Conteúdo da pasta

- `Radius Site.dc.html`: landing importada do Claude Design, com as imagens já ligadas.
- `image-slot.js`, `support.js`: runtime do protótipo, sem alterações.
- `radius-imagens/`: fotos extraídas de `Downloads/radius-imagens.zip`.

## Correções de imagem feitas (2026-12-08)

No original, nenhum `<image-slot>` tinha `src`. Ele ficava só com o placeholder e dependia de alguém arrastar as fotos.
- Cada slot agora recebe `src="radius-imagens/..."`, seguindo a seção 9 do brief.
- Os cards de Ressonância e Raio-X recebem o caminho pelo array `MODS`, no 6º campo.
- O logo do footer usava o mesmo id do logo do header (`logoradius`). Mudou para `logoradius-footer`, porque cada slot precisa de um id único.
- Verificado no navegador: as 13 imagens carregam.
- Para abrir, sirva a pasta por HTTP, por exemplo com `python -m http.server`. Abrir com duplo clique não funciona, porque o protótipo busca arquivos com `fetch`.

## Ajustes de 2026-12-08 (2ª rodada)

- **Logo:** criei `site/logoradius-transparente.png`, sem as margens brancas e com fundo transparente. No header e no footer ele entra como `<img>` com 48px de altura, em vez de `image-slot`.
- **Cards de exames:** os 8 cards agora têm foto.
  - Ressonância usa `site/banner1-recorte.jpg`, que é só o trecho do aparelho Philips. O `banner1.jpg` original tem texto embutido.
  - As outras 7 vêm do Wikimedia Commons, em `radius-imagens/web/`, com licença livre e crédito no próprio card. O `rad.jpg` foi trocado porque é uma imagem esmaecida, quase branca.
  - Se o site for ao ar, trocar essas fotos por fotos da própria clínica.

| Card | Arquivo | Autor / licença |
|---|---|---|
| Ultrassonografia | web/ultrassom.jpg | Goleisureintl, CC BY 4.0 |
| Radiologia Geral | web/raio-x.jpg | Rtstudents, CC BY-SA 3.0 |
| Mamografia | web/mamografia.jpg | Bill Branson / NIH, domínio público |
| Densitometria | web/densitometria.jpg | Kevin, CC BY-SA 2.0 |
| Doppler | web/doppler.jpg | Mme Mim, CC BY-SA 4.0 |
| Elastografia | web/elastografia.jpg | Goleisureintl, CC BY 4.0 |
| Procedimentos | web/biopsia.jpg | Thirteen Of Clubs, CC BY-SA 2.0 |

- **Corpo clínico:** 8 profissionais **fictícios**, com nomes, CRM e RQE inventados. Não usei pessoas famosas reais, porque o site apresentaria essas pessoas como médicos da Radius. Antes de publicar, trocar pelo corpo clínico real.

## Mapa de imagens (seção 9 do brief)

| Lugar no site | Arquivo |
|---|---|
| Header, footer, app, painel | `site/logoradius.png` |
| Hero desktop | `google-maps/fachada-angulo.jpg` (overlay escuro) |
| Hero mobile | `google-maps/fachada-portao.jpg` (overlay escuro) |
| Card Ressonância | `site/banner1.jpg` |
| Card Raio-X / Radiologia | `site/rad.jpg` |
| Demais modalidades | ícones (sem foto) |
| Estrutura (galeria) | `recepcao-principal.jpg`, `sala-espera-corredor.jpg`, `cafe-cortesia.jpg`, `estacionamento.jpg`, `escada-interna.jpg` |
| Quem somos | `google-maps/fachada-lateral.jpg` |
| Corpo clínico | avatar com iniciais, nomes "[a definir]" — **sem fotos de pessoas** |
| Como chegar | `google-maps/entrada-placa.jpg` — legenda "Procure esta placa na entrada" |
| Início do agendamento | `sala-espera-corredor.jpg` desfocada |
| Tela de confirmação | `entrada-placa.jpg` |
| Login do painel | `recepcao-principal.jpg` desfocada |
| Check-in | `recepcao-balcao.jpg` / `balcao-atendimento.jpg` |
| **Não usar como destaque** | `site/banner.jpg`, `site/banner2.jpg` (texto embutido, baixa resolução) |

## Rodar e publicar

- **Local:** `python -m http.server 8765` nesta pasta e abrir http://127.0.0.1:8765/
- **GitHub Pages:** em Settings → Pages → *Deploy from a branch* → `main` / `(root)`. O `index.html` redireciona para `Radius Site.dc.html`, e o `.nojekyll` evita que o Jekyll esconda arquivos.
  - Repositório privado só publica no Pages com plano pago (Pro/Team). No plano grátis, é preciso tornar o repositório público.
- **Pendente:** `Radius Painel.dc.html`, o painel da recepção, ainda não foi importado. O link "Acesso da equipe" no rodapé dá 404.
