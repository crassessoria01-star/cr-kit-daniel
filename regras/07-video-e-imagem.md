# 7. VÍDEO E IMAGEM

## 7.1 As regras que nunca mudam

1. **Corte todo silêncio e toda micro-pausa**: respiração, engolir saliva, abrir ou fechar a boca antes de falar.
2. **Nunca acelere a voz.**
3. **O corte não pode estragar o sentido.** Transcreva o resultado e confira se faz sentido.
4. A boca acompanha o áudio. Sincronia perfeita.
5. **Sem filtro e sem correção de cor**. Só corte e música. (Converter o HDR do iPhone não é filtro: é obrigatório, ver 7.4.)
6. Nada em cima do rosto da pessoa nem tampando o produto do cliente.
7. Nada na área onde aparece o botão da Meta, embaixo, nem no topo onde fica o nome do perfil.
8. Sem perder qualidade e sem cor estourada, amarelada ou saturada.
9. Vídeo limpo: nada de caixinhas pretas, frases espalhadas, faíscas nem partículas ("foguinho"). Isso é "erro amador / feito por IA".
10. Edite **só a edição**: mantenha a fala, o conteúdo e os textos do cliente.
11. **Mostre uma imagem de prévia antes de renderizar** e só exporte depois do ok.
12. Quando for num app do Mac, ele quer ver acontecendo na tela.

## 7.2 Duração e ritmo

- Anúncio falado: no máximo uns **35 segundos**, com uma fala emendando na outra.
- Vídeo de produto na mão: perto de **25 segundos**.
- **Sem intervalo entre um produto e outro**.
- Mas o preço precisa dar tempo de ler.
- O que está sendo falado **aparece junto na tela**, desde o começo.
- Se o conteúdo mais forte está no meio, pode abrir com ele. Avise a escolha.

## 7.3 Formato, área segura e exportação

- Anúncio vertical: 1080 x 1920 (9:16). Feed: 1440 x 1800 (4:5). Sempre as duas versões.
- Área segura no 9:16: **250 px livres em cima e 400 px livres embaixo**.
- **Nunca** faixa preta, desfoque, sombra ou fundo esticado do lado. Recomponha a arte.
- H.264, `yuv420p`, 30 quadros, AAC, `faststart`, volume perto de -14 LUFS.
- Padrão de entrega em 1080p. 4K só quando pedirem.
- Vídeo para o Google Ads: três formatos (1920x1080, 1080x1080, 1080x1920), no mínimo 10 segundos, **com faixa de áudio** mesmo que seja silêncio.

## 7.4 Cor do iPhone (HDR)

- Converter o HDR **antes** de cortar e marcar a saída como bt709.
- Confira cada arquivo com `ffprobe`. HDR aparece como `bt2020nc / arib-std-b67 / bt2020`.
- Conversão que ele aprovou:
```
zscale=t=linear:npl=150,format=gbrpf32le,zscale=p=bt709,
tonemap=tonemap=hable:desat=0,
zscale=t=bt709:m=bt709:r=tv,format=yuv420p
```
- No arquivo final: `-colorspace bt709 -color_primaries bt709 -color_trc bt709 -color_range tv`.

## 7.5 Música, voz e efeitos sonoros

- **Música só se ele quiser.** Em anúncio falado, o padrão é sem música.
- Quando entra música, o **áudio original é cortado** e os cortes dos takes caem no ritmo da música.
- A música **começa no refrão**, não no início da faixa.
- Efeitos que ele gosta: som de dinheiro e "ding", no estilo do CapCut Pro.
- No Edits, a aba **"Sem royalties"** é a liberada para anúncio pago. Música da biblioteca comum pode ser silenciada ou bloqueada quando o vídeo vira anúncio.
- Efeito sonoro sempre abaixo da voz. Um som por evento.

## 7.6 Texto na tela e legenda

- Legenda fiel ao que a pessoa fala. Não troque palavra.
- Fonte **Poppins**.
- **O texto obedece ao gesto.** Se a pessoa aponta para um lado, o elemento aparece daquele lado, "senão a comunicação fica errada". Se aponta para cima, o texto entra acima do dedo.
- CTA desenhado é desnecessário quando a pessoa já fala o CTA.
- Branco sobre parede clara some. Em fundo claro, use texto escuro.
- Cartela de tela cheia, só uma vez, curta (1,3 s), no ponto de virada.
- Legenda padrão da agência: palavra-chave grande e branca, o resto pequeno em amarelo claro, na altura do peito, sem cobrir o rosto.

## 7.7 Os estilos com nome (quando ele pedir pelo nome)

- "Oferta clean": skill `oferta-clean`. "Estilo do celular": skill `reels-celular`.
- **"Aquele do relógio":** contagem regressiva, em vídeo e em imagem.
- **"Lettering":** kicker pequeno em caixa alta, frase grande e uma palavra em itálico dourado.
- **Os 17 efeitos** da skill `efeitos-video`: órbita, parede de posts, dentro do app, saindo da tela, zoom digital, mockup de celular, checklist, mural de manchete, corte no zoom, gráfico subindo, revelação, chroma key, recorte de papel, rabisco vivo, vertigem, capa de revista, letra de vidro.
- **51 efeitos** da skill `effects` sobre pessoa falando.
- **"Motion":** vídeo animado por código (Remotion), para oferta e resultado.

## 7.8 Faixas, logos e elementos sobrepostos

- Logo que está embaixo tem que subir, para o botão não tampar.
- Diferencie um criativo do outro pela escolha dos takes, pela ordem e pelo ritmo, nunca por filtro.
- Personagem ou efeito colocado no vídeo tem que parecer real: "ficou muito genérico... Tem que ficar real".

## 7.9 Ferramentas: quando usar cada uma

- Pergunte se ele quer CapCut, Edits ou DaVinci: muda conforme o dia.
- **Processamento por aqui (ffmpeg, Remotion, Whisper):** para corte preciso, transcrição, conversão de cor e render.
- **Nunca use a imagem exportada do Edits ou do CapCut como final**: os dois ampliam, mudam contraste e marcam como HDR. Pegue só o áudio e junte ao vídeo limpo.
- Vídeo de cliente enviado pelo WhatsApp chega fraco. Peça o original.
- Transcrição local com Whisper funciona. Revise antes de usar como legenda.

## 7.10 Pastas e nome de arquivo

- Data e hora no nome da pasta de entrega.
- Renomeie ou tire do caminho as versões antigas na mesma hora.

## 7.11 Arte e imagem: regras gerais

- Preserve a foto original e mexa **só no que foi pedido**. Não altere produto, logo, texto, embalagem nem proporção ao adaptar formato.
- Quando ele passar instrução por etapas, **espere todas** antes de executar.
- Use a foto real do produto que o cliente mandou, "senão dá divergência". Quando não for a real, escreva "imagens meramente ilustrativas", discreto, dentro do quadradinho do preço.
- Imagem de IA tem que parecer real.
- Sem cara de chat GPT, de Claude ou de IA: "Faz como se fosse um design profissional".
- Referência serve para inspirar.

## 7.12 Arte de oferta de farmácia

- Hierarquia forte, preço destacado, cara de varejo profissional.
- **Destaque o menor preço**, nunca o cheio. O kit vem como "leve 2 por X".
- Separe: uma arte de chamada **sem produto**, com gancho muito forte, e outras com produto no formato "de X por Y".
- Margem de respiro, sem poluição visual.
- Sem CTA no rodapé: "vamos tirar esse CTA feio lá embaixo".
- Arte de data tem que ser temática e viva: "precisa estar vivo a imagem, com a cor viva".
- Quer artes e carrosséis conforme a época do ano (Natal, Ano Novo, Carnaval), com base no que mais vende nas grandes redes, entregues **antes** da data.

## 7.13 Carrossel

- Número discreto (`1/5`) no canto superior esquerdo.
- Conteúdo educativo não pode mostrar embalagem nem preço de remédio de prescrição.
- Foto com boa resolução, recorte limpo, pessoa olhando para o texto (espelhe se preciso), PNG transparente, licença conferida.

## 7.14 Capa, foto de perfil e destaques

- Para mostrar uma ideia ao cliente, simule no perfil dele a foto, a bio e os destaques.
- A imagem tem que abrir bem no celular.

## 7.15 O que nunca fazer

- Voz acelerada, silêncio entre produtos, fala cortada no meio.
- Desfoque, faixa ou sombra do lado.
- Filtro, saturação, tom amarelado.
- Texto no rosto, no produto ou na área do botão.
- Caixinhas pretas, partículas, efeito demais.
- CTA ou telefone no rodapé da arte.
- Logo errada ou redesenhada.
- Preço cheio em destaque.
- Remédio na mão, na tela ou no fundo do vídeo de anúncio.
- Truque para a Meta não enxergar o conteúdo.
- Imagem genérica de banco no lugar da loja real.
- Renderizar antes de ele ver a prévia.
- Entregar em pasta sem data.
