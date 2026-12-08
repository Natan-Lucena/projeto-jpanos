# Brief de Produto — Radius Clínica de Imagem
## Protótipo inicial: Site institucional + Agendamento online + Painel da recepção

> Origem: brief colado pelo usuário em 2026-12-08.

---

## 0. Instruções para o protótipo

- Gerar um **protótipo navegável** com 3 superfícies:
  1. **Landing page**, desktop e mobile.
  2. **Fluxo de agendamento do paciente**, mobile-first e responsivo.
  3. **Painel da recepção**, desktop.
- Idioma: **português do Brasil**. Tom acolhedor, claro e sem jargão médico desnecessário.
- Usar os **dados de exemplo da seção 8**. Nada de lorem ipsum.
- Usar as **imagens anexadas** (seção 9) nos lugares indicados. Onde faltar foto, usar ícones ou ilustrações neutras, nunca fotos de pessoas inventadas.
- Seguir os **design tokens da seção 10** e as regras de acessibilidade (WCAG 2.1 AA).
- Prioridade: o fluxo de agendamento é o coração do produto e precisa ser o mais polido.

---

## 1. Contexto do cliente

**Radius – Clínica de Imagem**, clínica de diagnóstico por imagem em Fortaleza/CE.
- Endereço: R. Padre Valdevino, 317, Aldeota, Fortaleza/CE, CEP 60135-040.
- Mais de 24 anos de mercado. Certificada pelo CBR (Colégio Brasileiro de Radiologia) em Mamografia.
- Tem estacionamento próprio e café de cortesia.
- Os resultados de exames ficam num portal externo (NAJA), que só recebe um link no site.

**Situação atual:**
- O site é simples e não tem agendamento. O Instagram não tem nenhum post.
- O agendamento é **100% manual pelo WhatsApp**.
- Nota **3,3 no Google** com 544 avaliações. As reclamações mais frequentes:
  - "Passei 4 dias mandando mensagem pra conseguir agendar."
  - "Agendei para as 14h, mas o atendimento é por ordem de chegada."
  - "Não entenderam/não avisaram direito o preparo do exame."

---

## 2. Problema e objetivo

**Problema:** agendar um exame é lento, sujeito a erro e opaco. O paciente não sabe se há horário, não recebe o preparo de forma clara e chega sem saber quanto tempo vai esperar.

**Objetivo do produto:** permitir que o paciente **agende sozinho, em menos de 3 minutos**, já recebendo o preparo do exame e os lembretes. Ao mesmo tempo, a recepção ganha uma agenda organizada.

**Métricas de sucesso (para orientar o design):**
- % de agendamentos feitos online em vez de pelo WhatsApp
- Taxa de faltas (no-show)
- Tempo médio para concluir um agendamento
- Nota no Google (meta: 3,3 → 4,2+)

---

## 3. Personas

**P1 — Paciente (principal)**
- Adulto entre 25 e 65 anos, com pedido médico em mãos, usando o celular. Com frequência tem convênio (Unimed, Cassi, Camed etc.).
- Quer saber: quais exames a clínica faz, se aceita o convênio dele, o horário mais próximo e qual o preparo.
- Dores: não consegue falar com ninguém e tem medo de errar o preparo e perder o exame.

**P2 — Paciente idoso ou com pouca familiaridade digital**
- Precisa de letra grande, botões grandes, poucos passos e um caminho alternativo visível ("Prefiro falar no WhatsApp" ou "Ligar").

**P3 — Recepcionista**
- Gerencia a agenda do dia, faz o check-in, confirma convênios, remarca e encaixa pacientes.
- Quer ver de relance quem chega, quem confirmou, quem faltou e quais pedidos médicos estão pendentes.

---

## 4. Escopo do protótipo

**Dentro do escopo:**
- Landing page completa
- Página de detalhe de exame (1 modelo, preenchida com "Ultrassonografia de Abdome Total")
- Fluxo de agendamento completo (7 passos + confirmação)
- "Meus agendamentos" (ver, remarcar, cancelar)
- Painel da recepção: agenda do dia, detalhe do agendamento e configuração de exames

**Fora do escopo (só indicar com link ou placeholder):**
- Resultados de exames (o link abre o portal externo NAJA)
- Pagamento online
- Login com senha: o acesso é por **CPF + código via WhatsApp/SMS**

---

## 5. Arquitetura de informação

```
Landing (/)
├── Exames (/exames)
│   └── Detalhe do exame (/exames/ultrassom-abdome-total)
├── Convênios (âncora)
├── Estrutura (âncora)
├── Quem somos (âncora)
├── Contato e Como chegar (âncora)
├── Resultados → link externo (portal NAJA)
└── Agendar (/agendar) → fluxo de agendamento
    └── Meus agendamentos (/meus-agendamentos)

Painel da recepção (/painel)
├── Agenda do dia
├── Detalhe do agendamento (drawer)
├── Novo agendamento / encaixe
└── Configurações → Exames (duração, preparo, convênios)
```

---

## 6. Landing page — seção por seção

**Header (fixo)**
- Logo à esquerda.
- Menu: Exames · Convênios · Estrutura · Quem somos · Contato.
- À direita: link "Resultados de exames" e botão primário **"Agendar exame"**.
- No mobile: menu hambúrguer e botão "Agendar" sempre visível.

**Hero**
- Foto: `fachada-angulo.jpg` no desktop e `fachada-portao.jpg` no mobile, com overlay escuro para o texto ficar legível.
- Título: **"Agende seu exame de imagem online, em poucos minutos."**
- Subtítulo: "Mais de 24 anos de diagnóstico por imagem em Fortaleza. Escolha o exame, o horário e receba o preparo direto no WhatsApp."
- Botões: **"Agendar exame"** (primário) e "Falar no WhatsApp" (secundário).
- Selos abaixo: "Certificação CBR em Mamografia" · "Estacionamento próprio" · "Mais de 15 convênios".

**Busca rápida de exame**
- Campo "Qual exame você precisa fazer?" com autocomplete (ex.: digitar "joelho" sugere "Ressonância de Joelho").
- Chips com as modalidades: Ressonância · Ultrassom · Raio-X · Mamografia · Densitometria · Doppler · Biópsias.

**Como funciona** (3 passos com ícones)
1. Escolha o exame e o convênio.
2. Escolha dia e horário.
3. Receba a confirmação e o preparo no WhatsApp.

**Exames**
- Grid de cards por modalidade: ícone ou imagem, nome, 1 linha de descrição e "Ver exames". Clicar abre a lista ou o detalhe.
- Imagens: `banner1.jpg` no card de Ressonância e `rad.jpg` no card de Raio-X. As demais modalidades usam ícones.

**Convênios**
- Grade de logos ou nomes: Unimed, Amil, Assefaz, Cafaz, Camed, Cassi, Conab, Famed, Geap, IPM, ISSEC, Postal Saúde, Saúde Caixa, PF Saúde, Saúde da Gente, SESC, mais "Particular".
- Nota: "Alguns exames exigem autorização prévia do convênio. Avisamos você no agendamento."

**Estrutura e conforto**
- Galeria com `recepcao-principal.jpg`, `sala-espera-corredor.jpg`, `cafe-cortesia.jpg`, `estacionamento.jpg` e `escada-interna.jpg`.
- Destaques: Estacionamento próprio · Café de cortesia · Acessibilidade · Ressonância Philips.

**Quem somos**
- Texto curto sobre os 24+ anos, a missão e a certificação CBR. Foto `fachada-lateral.jpg`.

**Corpo clínico**
- Cards com foto, nome, CRM e RQE, e especialidade. No protótipo, usar avatar com iniciais e nomes de exemplo marcados como "[a definir]".

**Resultados de exames**
- Faixa: "Seus resultados ficam prontos em até 3 dias úteis." Botão "Acessar portal de resultados" (link externo).

**Contato e Como chegar**
- Mapa, endereço, horário (Seg a Sex, 7h às 18h), telefone (85) 3201-1515, WhatsApp e `entrada-placa.jpg` com a legenda "Procure esta placa na entrada".

**Footer**
- Logo, contatos, links, redes sociais, política de privacidade (LGPD) e responsável técnico (placeholder).

**Botão flutuante de WhatsApp** no canto inferior direito.

---

## 7. Fluxo de agendamento (paciente)

Mobile-first, um passo por tela, com barra de progresso ("Passo 2 de 6"), botão "Voltar" e resumo recolhível no topo.

**Passo 1 — Exame**
- Busca com autocomplete e lista agrupada por modalidade.
- Cada item mostra o nome, a duração estimada e o selo "Exige preparo" quando for o caso.
- Opção "Tenho mais de um exame no mesmo pedido" permite adicionar outro exame (máximo de 3).

**Passo 2 — Convênio**
- Opções: "Particular" ou lista de convênios (radio com busca).
- Se o convênio exige autorização para o exame: alerta informativo "Este exame precisa de autorização da [Unimed]. Você pode agendar agora e nossa equipe confirma em até 24h úteis."
- Se for particular: mostrar o valor do exame e as formas de pagamento (Pix, cartão em até 4x, dinheiro).

**Passo 3 — Data e horário**
- Calendário mensal com os dias disponíveis destacados e os indisponíveis desabilitados.
- Ao escolher o dia, aparecem os horários em chips, agrupados por período (Manhã e Tarde).
- Destaque no topo: "Próximo horário disponível: amanhã, 08:40".
- Estado vazio: "Sem horários neste dia. Tente outra data ou entre na lista de espera."

**Passo 4 — Seus dados**
- Campos: CPF (com máscara), nome completo, data de nascimento, celular/WhatsApp, e-mail (opcional).
- Se for convênio: número da carteirinha.
- Checkbox de consentimento LGPD.
- Se o CPF já estiver cadastrado, os dados são preenchidos e o paciente só confirma.

**Passo 5 — Pedido médico**
- Upload de foto ou PDF (abre a câmera no mobile).
- Opção "Vou levar no dia" para quem não tem o pedido em mãos.
- Mostrar a pré-visualização da imagem enviada.

**Passo 6 — Revisão**
- Resumo: exame, data e horário, convênio, dados do paciente.
- **Card de preparo em destaque.** Exemplo: "Jejum de 6 horas. Beba 4 copos de água 1h antes e não urine."
- Botão **"Confirmar agendamento"**.

**Tela final — Confirmado**
- Ícone de sucesso: "Agendamento confirmado!"
- Card com data, hora, endereço, botão "Adicionar ao calendário" e "Como chegar" (com `entrada-placa.jpg`).
- Texto: "Enviamos a confirmação e o preparo para o seu WhatsApp. Vamos lembrar você 24h antes."
- Orientação: "Chegue 15 minutos antes, com documento com foto, carteirinha e pedido médico."
- Botões: "Ver meus agendamentos" e "Agendar outro exame".

**Meus agendamentos**
- Acesso por CPF + código enviado no WhatsApp.
- Lista de próximos e anteriores. Cada card mostra status (Confirmado · Aguardando autorização · Cancelado · Realizado) e as ações Remarcar, Cancelar e Ver preparo.

**Mensagem de WhatsApp de confirmação** (mockup da conversa):
> Olá, Maria! Seu exame está confirmado ✅
> 📋 Ultrassonografia de Abdome Total
> 📅 Qui, 17/12 às 08:40
> 📍 Clínica Radius — R. Padre Valdevino, 317, Aldeota
> ⚠️ Preparo: jejum de 6h; beba 4 copos de água 1h antes e não urine.
> Responda 1 para confirmar presença ou 2 para remarcar.

---

## 8. Dados de exemplo

> ⚠️ Durações, preparos e valores são **exemplos para o protótipo**. Eles precisam ser validados com a clínica antes de qualquer uso real.

| Modalidade | Exame | Duração | Preparo (exemplo) | Valor particular (exemplo) |
|---|---|---|---|---|
| Ressonância Magnética | RM de Crânio | 30 min | Retirar objetos metálicos; informar marca-passo ou implantes | R$ 650 |
| Ressonância Magnética | RM de Joelho | 30 min | Retirar objetos metálicos | R$ 600 |
| Ressonância Magnética | RM de Coluna Lombar | 30 min | Retirar objetos metálicos | R$ 650 |
| Ressonância Magnética | RM de Pelve (endometriose profunda) | 45 min | Preparo intestinal específico (instruções enviadas) | R$ 900 |
| Ultrassonografia | US Abdome Total | 20 min | Jejum de 6h; bexiga cheia | R$ 180 |
| Ultrassonografia | US Transvaginal | 20 min | Sem preparo | R$ 160 |
| Ultrassonografia | US de Mamas | 20 min | Sem preparo | R$ 160 |
| Ultrassonografia | US de Tireoide | 15 min | Sem preparo | R$ 150 |
| Doppler | Doppler de Carótidas | 30 min | Sem preparo | R$ 250 |
| Elastografia | Elastografia Hepática (ARFI) | 20 min | Jejum de 4h | R$ 300 |
| Mamografia | Mamografia Digital | 15 min | Não usar desodorante ou talco | R$ 140 |
| Mamografia | Tomossíntese | 20 min | Não usar desodorante ou talco | R$ 280 |
| Radiologia Geral | Raio-X de Tórax | 10 min | Sem preparo | R$ 80 |
| Radiologia Geral | Raio-X de Coluna | 10 min | Sem preparo | R$ 90 |
| Densitometria | Densitometria Óssea | 15 min | Sem cálcio 24h antes | R$ 150 |
| Procedimentos | Punção/Biópsia guiada por US | 40 min | Avaliação prévia; acompanhante obrigatório | Sob consulta |
| Procedimentos | Biópsia Prostática com Fusão | 60 min | Preparo e medicação conforme orientação médica | Sob consulta |

**Horário de funcionamento:** Seg a Sex, 07:00–18:00 (validar sábado).
**Pacientes de exemplo:** Maria Oliveira (Unimed), José Santos (Particular), Ana Lima (Cassi), Francisco Pereira (Camed), Joana Costa (Saúde Caixa).
**Status de agendamento:** Agendado · Confirmado pelo paciente · Aguardando autorização · Em espera (check-in feito) · Em atendimento · Realizado · Faltou · Cancelado.

---

## 9. Imagens (anexar ao Claude Design)

Pasta `radius-imagens/` (do .zip):

**Obrigatórias**
| Arquivo | Onde usar |
|---|---|
| `site/logoradius.png` (400×148, fundo branco) | Header, footer, telas do app e painel |
| `google-maps/fachada-angulo.jpg` (1552×1200) | Hero desktop |
| `google-maps/fachada-portao.jpg` (774×1032, vertical) | Hero mobile |
| `google-maps/recepcao-principal.jpg` (1599×1200) | Estrutura; fundo da tela de login do painel |
| `google-maps/sala-espera-corredor.jpg` (1599×1200) | Estrutura; fundo desfocado do início do fluxo de agendamento |
| `google-maps/entrada-placa.jpg` (900×1200) | Como chegar; tela de confirmação |
| `google-maps/cafe-cortesia.jpg` (900×1200) | Estrutura e conforto |
| `google-maps/estacionamento.jpg` (1600×900) | Estrutura e conforto |

**Complementares**
| Arquivo | Onde usar |
|---|---|
| `site/banner1.jpg` (aparelho de RM Philips) | Card de Ressonância |
| `site/rad.jpg` (raio-X P&B) | Card de Radiologia |
| `google-maps/fachada-lateral.jpg` | Quem somos |
| `google-maps/fachada-principal.jpg` | Como chegar (alternativa) |
| `google-maps/escada-interna.jpg` | Galeria |
| `google-maps/recepcao-balcao.jpg` / `balcao-atendimento.jpg` | Galeria; tela de check-in |
| `google-maps/predio-estacionamento.jpg` / `area-externa-banco.jpg` | Galeria |

**Não usar como imagem de destaque:** `site/banner.jpg` e `site/banner2.jpg`. Eles têm texto embutido e baixa resolução, e servem só como referência de conteúdo.

---

## 10. Design tokens

**Marca** (extraída do logo: "RADiUS" cinza com o "i" e o arco em verde)

| Token | Hex | Uso |
|---|---|---|
| `brand-green` | `#64BE1E` | Ícones, ilustrações, detalhes, arco decorativo (não usar para texto sobre branco) |
| `brand-green-dark` | `#3D7F0E` | **Botões primários, links e texto verde** (contraste ≥ 4.5:1 com branco) |
| `brand-green-50` | `#EEF7E6` | Fundos de seção, chips selecionados, cards de preparo |
| `brand-gray` | `#989898` | Elementos decorativos (não usar para texto) |
| `text-primary` | `#1F2A1F` | Texto principal |
| `text-secondary` | `#5B6470` | Texto de apoio |
| `border` | `#E2E6E0` | Bordas e divisores |
| `bg` | `#FFFFFF` / `#F7F9F6` | Fundos |
| `info` | `#1D6FB8` | Alertas informativos (autorização de convênio) |
| `warning` | `#B45309` / fundo `#FEF3C7` | Card de preparo, avisos |
| `danger` | `#B42318` | Erros, cancelamento |
| `success` | `#3D7F0E` | Confirmações |

> O site atual usa verde-azulado (teal), que **não combina com o logo**. O novo design segue o verde da marca.

**Tipografia**
- Títulos: **Poppins** (600/700), arredondada, combina com o logo.
- Texto: **Inter** (400/500/600).
- Tamanho base de **16px** no mobile; nunca menor que 14px. Títulos do hero com 40–48px no desktop e 28–32px no mobile.

**Forma e espaçamento**
- Raio: 12px em cards, 10px em botões e inputs, pílula em chips.
- Espaçamento em grid de 8px.
- Sombras suaves; cards brancos sobre fundo `#F7F9F6`.
- Elemento gráfico de marca: **arco verde** (vindo do logo), usado como divisor de seções ou moldura de fotos.

**Acessibilidade (obrigatório)**
- Contraste AA em todo o texto.
- Área de toque mínima de 44×44px.
- Foco visível em todos os elementos interativos.
- Formulários com label sempre visível (não só placeholder) e mensagens de erro em texto, não só por cor.
- Calendário e chips de horário navegáveis por teclado.
- Status de agendamento indicados por ícone + texto, não só por cor.

---

## 11. Painel da recepção (desktop)

**Login:** fundo `recepcao-principal.jpg` desfocado, logo e campos de e-mail e senha.

**Agenda do dia** (tela principal)
- Topo: data com setas, filtros (modalidade, sala ou aparelho, status, convênio), busca por nome ou CPF e botão **"+ Encaixe"**.
- Cards de resumo: Agendados hoje · Confirmados · Aguardando autorização · Check-in feito · Faltas.
- Visão em **colunas por sala ou aparelho** (RM · US Sala 1 · US Sala 2 · Mamografia · Raio-X · Densitometria), com blocos de horário coloridos por status, mais uma alternativa em lista.
- Cada bloco mostra horário, nome do paciente, exame, convênio e ícones (📎 pedido anexado · ⚠️ autorização pendente · ✅ confirmou no WhatsApp).

**Drawer de detalhe do agendamento** (abre ao clicar no bloco)
- Dados do paciente, exame, convênio e carteirinha, pedido médico (thumbnail que amplia) e histórico.
- Ações: **Fazer check-in** · Marcar autorização aprovada · Remarcar · Cancelar · Marcar falta · Reenviar preparo no WhatsApp.

**Configurações → Exames**
- Tabela com exame, modalidade, sala, duração, exige preparo (sim/não), convênios aceitos e um toggle de "Ativo para agendamento online".
- Edição do texto de preparo, que é o mesmo enviado ao paciente.

---

## 12. Estados e casos de borda para desenhar

- Carregando (skeleton) no calendário e na lista de horários
- Sem horários disponíveis, com opção de lista de espera
- CPF inválido e campos obrigatórios em branco
- Falha no upload do pedido (arquivo grande ou formato inválido)
- Convênio que não cobre o exame escolhido, com sugestão de "Particular" ou "Fale conosco"
- Horário ficou indisponível durante o fluxo: "Ops, alguém acabou de reservar este horário. Escolha outro."
- Cancelamento com confirmação em modal, informando a política (ex.: até 24h antes)
- Escape para atendimento humano em todos os passos: link discreto "Prefere agendar pelo WhatsApp?"

---

## 13. Conteúdo institucional (copy base)

- **Proposta de valor:** "Diagnóstico por imagem com tecnologia, cuidado e sem complicação para agendar."
- **Quem somos:** "Há mais de 24 anos, a Clínica Radius é referência em diagnóstico por imagem no Ceará. Unimos equipamentos modernos, equipe especializada e um atendimento humanizado para que você tenha resultados precisos com conforto."
- **Selo:** "Certificação do Colégio Brasileiro de Radiologia em Mamografia."
- **Contato:** (85) 3201-1515 · Ressonância (85) 3201-1520 · WhatsApp (85) 98967-8732 · R. Padre Valdevino, 317 – Aldeota, Fortaleza/CE.

---

## 14. Fora do protótipo, mas a considerar depois

- Integração com o sistema da clínica (NAJA) para usar uma agenda única
- Fluxo de autorização de convênios
- Pedido automático de avaliação no Google após o exame
- Painel de chamada na recepção (TV)
- Métricas de agendamento e faltas
