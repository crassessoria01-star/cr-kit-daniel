# 6. SITES E LANDING PAGES

## 6.1 LP Premium (regra fixa para toda LP ou site, mesmo que ele não diga "LP Premium")

- Use de verdade as skills: lp-sem-cara-de-ia, tasteskill-v2, impeccable-design, ui-ux-pro-max, apple-hig-designer. Animação: design-taste-frontend e emil-design-eng. Antes de publicar: lancamento-site.
- Letra **Poppins**, obrigatória.
- Cores tiradas da **logo do cliente**. Logo no topo.
- Botões de **WhatsApp e de ligar** no cabeçalho, no topo da página e flutuantes.
- Mapa real com o botão "Abrir rota no Google Maps".
- Rodapé com endereço, horário de funcionamento, **horário de entrega**, formas de pagamento e contatos.
- Página leve e rápida, para passar no PageSpeed Insights.
- Confira no celular e no computador antes de entregar.
- Entregue três coisas: o **zip** com `index.html` e a mídia na raiz, o **link** para visualizar e o **PDF "Página de Vendas"** para o cliente aprovar.

## 6.2 LP de farmácia

- **Cores de farmácia:** vermelho, azul e branco, com **fundo branco**. Nunca verde, nunca azul com amarelo.
- Visual premium no estilo da Apple, com efeito de vidro espelhado e blocos que entram animados conforme a pessoa rola a página.
- **Nunca cite medicamento, remédio, genérico, similar nem manipulado**. A pessoa percebe que é farmácia por outros sinais: logo, Farmácia Popular, perfumaria, serviços farmacêuticos, entrega, farmacêutico responsável.
- Os **6 benefícios** que chamam atenção no nicho: aberta 24 horas (só se for), entrega rápida, e "essas coisas de farmácia pra chamar atenção".
- Não use bolinha verde genérica nem emoji (🛵 💬 🟢) em botão. Use os ícones oficiais em SVG de WhatsApp e Instagram.
- Não destaque "Produtos Originais".
- Sem depoimento falso.
- Não escreva "entrega grátis" quando não é grátis. Use "delivery" ou "entrega".
- Não use iframe do Google Maps: trava dentro do navegador de aplicativos (Instagram, Facebook). Use uma imagem do mapa com botão para abrir no Google Maps.
- A imagem do mapa tem que ser **a do Google Maps de verdade**, clicável em qualquer ponto.
- Farmácia credenciada usa a **logo oficial "Aqui tem Farmácia Popular"**, nunca um selo verde caseiro.
- HTML leve, em torno de 880 KB, sem embutir a mesma imagem duas vezes.
- Avaliações: **só do Google Meu Negócio do cliente, só 5 estrelas, com comentário e nome real, as mais recentes primeiro**. Avaliação com mais de 2 anos vai sem data.
- "Cobre preço" sem citar produto. Exemplo: "Achou mais barato? A gente cobre".
- Perguntas frequentes (FAQ) sempre.
- RDC 96/2008: remédio de prescrição não aparece com imagem nem preço.

## 6.3 LP de serviço (chaveiro, gás, hotel de cães e outros)

- Mensagem do WhatsApp do nicho: "Olá, vim do site, gostaria de fazer um orçamento".
- Marque **todos** os botões de WhatsApp e de ligação com as conversões.
- Estrutura de negócio local: topo com oferta e foto real; como pedir ou como chegar; diferenciais com prova; avaliações reais; mapa; chamada final com uma ação só; rodapé completo.
- Links rastreados pelo Tintim entram exatamente como vieram, sem `?text=` nem parâmetro, com `target="_blank" rel="noopener"`. Se trocar `wa.me` por `tintim.link`, atualize o código de conversão para reconhecer `tintim.link`, senão a conversão zera.

## 6.4 Link na bio

- Paleta da marca, respiro, sem poluição, site como link principal, gatilhos de segurança, versão de celular e de computador, arte do topo inteira e sem corte.
- Entregue o arquivo **já com o link novo dentro**.

## 6.6 Sinais de IA proibidos

- Degradê roxo ou lilás, bolhas brilhando, fundo escuro com efeito em negócio local.
- Grade de três cards iguais (ícone, título, texto) como estrutura da página. Card dentro de card.
- Emoji no lugar de ícone. Ícone desenhado imitando marca real.
- Numeração 01, 02, 03 sem motivo.
- Texto genérico: "eleve", "jornada", "soluções completas", "desbloqueie", "experiência única".
- Tudo centralizado e simétrico, todas as seções com a mesma altura e o mesmo efeito ao rolar.
- Foto de banco no lugar de foto real do cliente. Se for provisória, liste no relatório.
- Depoimento, número, selo ou avaliação inventados.
- Borda colorida grossa na lateral de cards, sombra dura deslocada, texto com degradê sem motivo.
- Nada "avacalhado" nem fora de contexto.

## 6.7 Vídeo e imagem no site

- Vídeo do topo tem **duas versões**: horizontal no computador e mais quadrada no celular.
- Vídeo de demonstração não toca sozinho com som: "deixa pra pessoa tocar mesmo e ver o vídeo".
- Foto de produto no site vai **sem preço escrito**, só o produto, "organizado no padrão horizontal".
- Imagens em WebP, a do topo com prioridade alta e sem carregamento tardio, as outras com carregamento tardio.

## 6.8 Velocidade e celular

- A página tem que passar no **PageSpeed**.
- Fontes hospedadas junto do site, só os pesos usados, com pré-carregamento da principal.
- Arquivo `_headers` com cache longo para fontes e uma semana para imagens e vídeos.
- Desligue a medição de visitantes do Cloudflare (RUM), que derruba a nota no celular.
- Teste em 1440, 768, 390 e 320 px. Sem rolagem lateral. Botões com no mínimo 44 px.
- Contraste de texto 4,5:1. Um ou dois momentos de animação, não em tudo. Respeite "reduzir movimento".
- Tempo aceitável em loja: até 7 s na home, 5 s em categoria, 3 s em produto.

## 6.9 Ser recomendado por IA e aparecer no Google

- Dados estruturados do tipo certo (Pharmacy, LocalBusiness, FAQPage), `llms.txt`, `robots.txt`, `sitemap.xml` e `404.html`.
- Nome, endereço, telefone e horário **iguais** no site, no Google e nas listas.
- Nunca ofereça desconto em troca de avaliação.

## 6.10 Hospedagem e entrega

- **Cloudflare Pages**, um projeto por cliente.
- Sempre um **.zip com os arquivos na raiz** (`index.html` na raiz, mídia solta junto). É o que sobe sem dar erro 404.
- No envio, arraste a **pasta inteira**. Atualização é nova implantação no mesmo projeto.
- De preferência, a conta do Cloudflare é **do próprio cliente**.
- O Cloudflare Pages **substitui o site inteiro** a cada envio. Nunca suba só o arquivo alterado.
- Arrastar o zip no Cloudflare é sempre com ele. O resto você faz.
- Um site novo pode responder 522 nos primeiros segundos. Espere e recarregue.
- Confira o site no ar com uma busca sem cache. O navegador guarda a versão antiga e engana.
- **Nunca renomeie um artefato que é um site**: isso reescreve o título da página no Google.
- Zipar antes de mandar para o Mac, porque a transferência recomprime foto e vídeo.
- Pasta nova a cada versão, com data e hora no nome.

## 6.11 Trocar de hospedagem sem derrubar o site

- Regra dele: "sem deixar o site cair" e sem interferir na campanha.
- Só troque quando **o cliente aprovar** a versão nova.
- Ordem: publicar no endereço provisório, copiar todos os registros do domínio, conferir, trocar os servidores, ativar, esperar o certificado, ensaiar num subdomínio, virar o www, testar, virar a raiz, testar.
- A HostGator apaga os registros na hora da troca. Se o Cloudflare não estiver completo antes, o site cai.
- No dia da virada, não mexa no Google Ads.
- O site antigo fica publicado uns 30 dias como reserva.

## 6.15 E-commerce: o que a loja precisa ter

- Topo com barra de aviso, busca grande, categorias em bolinhas, botão de WhatsApp.
- Página de produto com foto boa, tabela de medidas, frete calculado, preço perto do botão, prova social.
- Frete grátis em cerca do dobro do ticket médio.
