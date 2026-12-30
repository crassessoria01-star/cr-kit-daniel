# 3. REGRAS DE GOOGLE ADS (TODAS, SEM EXCEÇÃO)

## 3.1 Checklist para montar uma campanha nova

1. Pegue o que falta com o Daniel ou no briefing: endereço, telefone fixo, WhatsApp, horário de funcionamento e de entrega, orçamento, site ou LP, entregáveis reais (entrega grátis? parcelamento? cobre oferta? Farmácia Popular? nota no Google?) e fotos.
2. **Confira se a tag está instalada no site e rastreando** antes de qualquer outra coisa.
3. Confira se as conversões existem: WhatsApp, ligar no site, chamada de anúncio de 60 segundos. Cada clique tem que gerar exatamente 1 conversão.
4. Rode o Planejador de palavras-chave: cidade do cliente, **último mês disponível**.
5. Separe os termos em ligação e WhatsApp, 50 em cada, sem repetir entre as campanhas.
6. Mostre ao Daniel a tabela termo + volume antes de colocar na campanha.
7. Escreva 15 títulos, 5 títulos longos e 5 descrições por campanha, ligados aos temas e aos entregáveis.
8. Monte 6 sitelinks para partes diferentes da LP, 8 a 9 frases de destaque e o snippet "Serviços".
9. Configure: raios com Presença, 3 idiomas, programação, canais em 0%, Maximizar conversões sem CPA, meta única, otimização de recursos desligada.
10. Coloque o recurso de chamada **só** na campanha de ligação e a mensagem de WhatsApp **só** na de WhatsApp, no nível da campanha.
11. Mostre tudo e **só publique com o ok dele**.
12. Depois de publicar: desligue de novo a otimização de recursos, confira os raios, adicione os temas se o rascunho falhou e acompanhe a revisão.

## 3.2 Estrutura

- **Duas Performance Max separadas por cliente: uma só de LIGAÇÃO e uma só de WHATSAPP.**
- As duas campanhas não podem competir entre si.
- O que importa no fim é conversão de verdade dos dois lados.
- O Google não coloca dois anúncios do mesmo anunciante no mesmo leilão. O problema de repetir tema é dividir orçamento e aprendizado.
- Um grupo de recursos por campanha: `LIGACAO - BAIRRO` e `WHATSAPP - BAIRRO`.

## 3.3 Nomenclatura

- Ligação: `ADS[DR][P-MAX][LEADS][LIGAÇÃO] dd-mm`
- WhatsApp: `ADS[DR][P-MAX][LEADS] dd-mm`
- Pesquisa: `ADS-[DR][SEARCH][LIGAÇÃO] dd-mm`
- O nome leva **a data em que a campanha foi ativada**, "para saber o dia em que entrou no ar".
- Na conta que já tem histórico, siga o formato que já está lá.

## 3.4 Conversões e tags (padrão da casa)

- Se as conversões que já existem na conta estiverem bagunçadas, instale no padrão da casa.
- Conversão só de **clique em botão de WhatsApp ou de ligar** na LP. Nunca rolagem nem clique qualquer.
- Conversão de ligação com duração mínima de **60 segundos**.
- Sempre confira se a tag está instalada no site e rastreando.
- Mensagens diferentes para saber a origem: site "Olá, vim do site, gostaria de fazer um pedido"; anúncio "Olá, vim do anúncio, gostaria de fazer um pedido".
- Clique em WhatsApp e em ligar é oportunidade, não venda.

| Ação | O que conta | Meta | Contagem | Janela de clique | Valor |
|---|---|---|---|---|---|
| `CONTATO VIA WHATSAPP [CR]` | clique em qualquer botão de WhatsApp do site | Contatos, principal | Uma | 90 dias | R$1 |
| `CLIQUE LIGAR SITE [CR]` | clique em qualquer botão de ligar do site | Contatos, principal | Uma | 90 dias | R$1 |
| `CHAMADAS VIA ANUNCIOS [CR]` | ligação feita pelo anúncio, 60 s ou mais | Leads de chamada | Uma | 30 dias (teto do Google) | R$1 |

- Atribuição baseada em dados, visualização engajada de 3 dias, visualização de 1 dia.
- "Chamadas a partir de anúncios" só aparece depois que o recurso de chamada entra na campanha.
- O Google cria sozinho a ação "AI-qualified call leads" com contagem Todas: confira para não contar a mesma ligação duas vezes.
- Na página, os botões levam a classe `js-wpp` (WhatsApp) e `js-call` (ligar). Nenhum link de WhatsApp ou `tel:` pode ficar sem classe.
- Teste: abrir a página não pode disparar conversão; 1 clique no WhatsApp gera 1 disparo; 1 clique em ligar gera 1 disparo.
- **Nunca clique em WhatsApp ou Ligar no site que já está no ar** só para testar: conta conversão. Se precisar testar, anote a data e avise.
- Ao instalar GA4 em site de cliente, **não substitua nem reconfigure a tag do Google** que já está instalada.
- Uma única tag por conta, em todas as páginas. O ID da tag começa com `AW-`; a ação é o que vem depois da barra.
- Modelo de código (troque os IDs pelos da conta):
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXXXX');
</script>
```
```html
<script>
var ADS={wpp:"AW-XXXXXXXXXXX/ROTULO_WPP",call:"AW-XXXXXXXXXXX/ROTULO_LIGAR"};
document.addEventListener("click",function(e){
  var a=e.target.closest(".js-wpp,.js-call");if(!a||!window.gtag)return;
  gtag("event","conversion",{send_to:a.classList.contains("js-wpp")?ADS.wpp:ADS.call,value:1.0,currency:"BRL",transport_type:"beacon"});
});
</script>
```

## 3.5 Meta de conversão da campanha

- Ligação: só **Leads de chamada**.
- WhatsApp: só **Contatos**.
- Remova metas extras que o Google coloca, como visualizações do YouTube.
- O Google recoloca "Leads de chamada" na campanha de WhatsApp quando existe recurso de chamada no nível da conta.

## 3.6 Lances e orçamento

- Orçamento é o valor exato que ele pedir.
- **Maximizar conversões, sem CPA desejado.** Clientes novos e atuais com o mesmo lance.
- CPA desejado não entra, mesmo que o Google recomende.
- Quando há bônus do Google em jogo (gastar um valor até uma data), faça a conta: quanto já gastou, quantos dias faltam, quanto precisa por dia, e diga se bate "com folga ou vai ficar na risca". Recomende a campanha com menor custo por conversão ou limitada pelo orçamento.
- Depois de bater o bônus, volte o orçamento ao valor normal.
- Se o lance manual não gasta, suba o lance; se perde muita impressão por orçamento, a verba é o limite.

## 3.7 Localização

- O **mesmo endereço da loja repetido em raios crescentes: 1 km, 2 km e 3 km** (e 4 e 5 km quando for o caso).
- Opção de local: **sempre "Presença"**, nunca "Presença ou interesse".
- O resumo da campanha às vezes mostra "Todos os países" mesmo com os raios certos. Confira nas configurações depois de publicar.

## 3.8 Horários e idiomas

- Programação = **horário de funcionamento que o cliente passa**. Não invente.
- Se a farmácia não é 24 horas, é proibido usar "24 horas" ou "24h" em tema, título ou texto.
- Sempre que ele perguntar, informe a programação de cada campanha (dia e hora).
- Idiomas: português, espanhol e inglês.

## 3.9 Canais da PMax

- "Personalizar para esta campanha": **Canais do Google em prioridade alta; Parceiros de pesquisa e Rede de Display em prioridade baixa com 0%**.
- O YouTube não dá para tirar: fica dentro de "Canais do Google".

## 3.10 Temas de pesquisa e palavras-chave

- Busque os termos de **"extrema intenção"** de quem quer ligar ou chamar no WhatsApp.
- Tire **do Planejador**, filtrado na cidade ou região do cliente e no **último mês**, nunca o período geral.
- Preencha **os 50 temas**, sem deixar de fora as palavras de maior volume e **sem completar com termo inventado**.
- Concorrente pode entrar como tema, só se aparecer com volume no Planejador.
- Nome de concorrente **nunca** aparece no texto do anúncio.
- Temas da ligação e do WhatsApp do mesmo cliente **não se repetem**.
  - Ligação: telefone, disk, número, aberta agora, mais próxima, concorrentes.
  - WhatsApp: pedir, preço, entrega, delivery, comprar, nome da farmácia, cidade.
- Tire do Planejador: manipulação, alto custo, cupom, site ou online, nomes de remédio, outras cidades, 24 horas (quando não for), termo sem volume.
- Conta sem gasto mostra volume em faixas (100 a 1 mil). Use uma conta com histórico só para pesquisar.
- Na Pesquisa com verba curta: correspondência de frase e exata, negativas desde o início, correspondência ampla automática desligada em termo genérico sem região.
- De 4 a 5 palavras por grupo. Revise os termos de pesquisa todo dia no começo, depois toda semana ou a cada 15 dias.
- Positivas: comprar, contratar, pedir, orçamento. Negativas: grátis, gratuito, barato, por conta própria.

## 3.11 Sinal de público

- **Não coloque interesses nem indicador de público na PMax**, "para não limitar a campanha". No máximo como observação.
- O curso manda testar dois sinais de público. Vale a regra dele.

## 3.12 Textos (limites e regras)

| Recurso | Quantidade | Limite |
|---|---|---|
| Títulos | 15 | 30 caracteres |
| Títulos longos | 5 | 90 caracteres |
| Descrições | 5 | a 1ª até 60, as outras até 90 |
| Sitelink | 6 | texto até 25, duas descrições até 35 cada |
| Frase de destaque | 8 a 9 | 25 caracteres |
| Snippet estruturado | 1 ou 2 | cabeçalho "Serviços" (e "Tipos" quando couber) |

- Títulos, títulos longos e descrições **ligados aos termos de pesquisa e aos entregáveis do cliente**.
- Título é para convencer, não só repetir a palavra-chave. Não copie os mesmos títulos entre campanhas.
- Farmácia: **nunca cite medicamento, remédio, genérico ou similar** em título, descrição, sitelink, snippet, frase de destaque ou tema, "senão o Google limita o alcance". Deixe claro que é farmácia por outros sinais (Farmácia Popular, perfumaria, convênio, farmacêutico, disk).
- "Entrega grátis" **só se o cliente tiver**.
- "24 horas" só na loja 24 horas.
- "Entrega rápida" e "receba no conforto de casa" podem ser usados.
- Título não pode ter ponto de exclamação e não pode citar marca de concorrente.
- Entregáveis que ele usa em farmácia: aberta 24 horas (só se for), perto de você, aberta agora, disk farmácia, tele-entrega, cobrimos qualquer oferta, parcelamento, Farmácia Popular, convênio, nota no Google, formas de pagamento, estacionamento.

## 3.13 Sitelinks, frases de destaque e snippets

- Sempre **os 6 sitelinks**, cada um levando para **uma parte diferente do site**, "para a pessoa clicar em mais lugares".
- Use link de trecho destacado, como ele ensinou: `https://site.com.br/#:~:text=Entrega%20gr%C3%A1tis`. Âncora (`/#precos`) também serve.
- O Google exige texto e URL únicos por sitelink. Não aceita `tel:` nem link do Google Maps. Para WhatsApp, use `wa.me` com mensagem pronta.
- Se o link de trecho não funcionar, o mínimo é que o sitelink leve para o site.
- **Sempre** snippet estruturado e frases de destaque. Campanha sem isso ele considera incompleta.
- Caminho de exibição com entregável do cliente: `/Entrega-Gratis`, `/24/Horas`, `/Tele-Entrega/30-Minutos`.

## 3.14 Chamada e mensagem

- Recurso no nível da **conta** aparece em todas as campanhas. Coloque o telefone dentro da campanha de ligação e pause o da conta, com ok dele.
- Confira os telefones e o número do WhatsApp de cada campanha.
- Recurso de mensagem: número, mensagem pronta e CTA ("Entre em contato", "Peça seu gás").

## 3.15 Imagens, vídeos e logo

- Vídeo com a fachada da loja rende mais. Sem vídeo, faça um motion graphic.
- Grupo de recursos **sempre completo**. Faltando imagem, pergunte: ele coloca na pasta para você subir.
- Sem foto do cliente, pode usar imagem e vídeo gerados por IA para subir a qualidade. Sem marca de terceiros.
- Vídeo de cliente **não vai no canal do YouTube dele**. Suba pela aba Upload do Google Ads e escolha o **canal de armazenamento de anúncios criado pelo YouTube**.
- Três formatos: horizontal 1920x1080, quadrado 1080x1080 e vertical 1080x1920, com no mínimo 10 segundos.
- **Vídeo vertical precisa ter faixa de áudio**, nem que seja silêncio, senão fica preso em "Rascunhos em andamento".
- Enquanto um vídeo processa, o grupo não salva. Espere, recarregue e adicione pela Biblioteca de recursos.
- De 15 a 20 fotos reais: fachada, balcão, gôndola, interior, entrega.
- Logotipo sem telefone e sem texto promocional: o Google reprova. A versão com telefone entra como imagem.

## 3.16 Otimização de recursos e recomendações do Google

- **Desative todas as melhorias automáticas**: personalização de texto, expansão de URL final, melhoria de imagem, imagens da página de destino, melhoria de vídeo.
- **O Google religa sozinho depois de publicar.** Confira sempre em Configurações, Otimização de recursos.
- Das recomendações para subir a pontuação, aplique **só vídeo e imagem que faltarem**.
- **O que ignorar das recomendações:** expansão de URL, CPA desejado, correspondência ampla, aplicação automática, aumento de orçamento sugerido, Parceiros de pesquisa e Display, interesses e sinais de público.
- Mesmo assim ele quer a campanha com pontuação boa e "nível de excelente": complete títulos, imagens, vídeos, sitelinks, frases e snippets.

## 3.17 Rede de Pesquisa

- Use o máximo de recursos: 15 títulos, 4 descrições, sitelinks, frases de destaque e snippets.
- CTR bom na Pesquisa no Brasil: 8% a 10%.
- Palavra-chave, anúncio e página falam do mesmo assunto.
- De 2 a 3 grupos: institucional (nome da marca), melhor serviço, variação dele. Três anúncios ativos por grupo.

## 3.18 E-commerce no Google

- Campanhas do e-commerce: institucional (só a marca), Pesquisa com termos do nicho, PMax e Shopping (melhor para público quente).
- Merchant Center com URL verificada, frete e contato certos antes de qualquer Shopping.

## 3.19 Políticas, verificação e pagamento

- Campanha limitada por "serviços de medicamentos controlados": ache a causa (tema, título, sitelink ou página), troque e peça revisão.
- Verificação de anunciante cai no celular e no rosto do cliente. É o cliente quem faz; oriente com passo a passo.
- Conta sem verificação concluída pode ser pausada: trate como urgente.
- Quer ser avisado se Google ou Meta **pararem de cobrar** (falha no cartão), mesmo em conta que paga no cartão.
- Leia a política da plataforma antes de aceitar cliente de nicho sensível: assistência técnica, shows, chaveiro.

## 3.20 Defeitos conhecidos do Google Ads e como contornar

- Rascunho de PMax falha ao salvar e os temas dão "erro desconhecido": publique sem temas e adicione depois em Grupos de recursos, Editar indicadores.
- Ao retomar um rascunho, **os 50 temas somem**. Confira antes de publicar.
- Se o Google pedir "Confirme sua identidade" no meio da edição, o que foi feito depois se perde.
- Link direto para o grupo de recursos dá 404: abra pela lista.
- "Destino que não funciona" pode ser cache de DNS antigo com o site no ar.
- Nome da empresa pode ficar "em análise" por dias. Editar o grupo devolve para revisão.
- Ligação com 0 impressões e WhatsApp rodando: veja a revisão dos recursos e tire os temas iguais.
- Para saber quem pausou uma campanha, abra o Histórico de alterações da conta.

## 3.21 Regras por objetivo

- **Ligação:** PMax própria, meta Leads de chamada, recurso de chamada na campanha, títulos com ligar, telefone, disk, por telefone. Sem WhatsApp.
- **WhatsApp:** PMax própria, meta Contatos, recurso de mensagem na campanha, títulos com pedir pelo WhatsApp e entrega. Sem ligação.
- **Visitas à loja:** exige Perfil da Empresa ligado à conta; comece com "Ver rota".
- **Vendas no site:** ver 3.18.

## 3.22 Rotina de acompanhamento

- Depois de publicar: revisão, impressões, temas, otimização de recursos, conversões chegando.
- Quando ele pedir "olha se tá tudo certinho", confira **e vá um item por vez**.
- Termos de pesquisa a cada 15 dias, anúncios toda semana, página todo mês ou trimestre.
