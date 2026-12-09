# Aprendizados dos testes

Registro do que funcionou e do que deu errado nos dois primeiros criativos (Saladas no Pote e Cartinhas de Natal). Leia antes de criar o seu.

## Gancho e atenção (de uma aula de mentoria, detalhes em `GUERRA_PELA_ATENCAO.md`)
- O criativo não vende: compra atenção e leva para a próxima etapa. Gancho fraco derruba tudo que vem depois.
- Projete o gancho em 3 camadas (visual, frase, ponte). O primeiro quadro precisa destoar do feed; criativo "feio e diferente" costuma ganhar do polido.
- Abra loops e feche só no fim; pergunta paradoxal vai na ponte e no corpo.
- Pesquise o que o público já comprou e viu, para não repetir padrão que ele associa a golpe.
- Ao testar ganchos, mude só o gancho e mantenha o corpo.
- Dor específica gera identificação; um criativo por ângulo e por dor, e quando um ângulo valida, lateralize dentro dele.
- Escreva na ordem das camadas (visual, conceito, argumento) e passe pelo checklist antes de subir: menos criativos, mais validados.
- Criativo é um cubo de 5 variáveis (ângulo, formato, avatar, hook, body). Mude uma por vez e anote na matriz (`examples/ads/matriz_modelo.csv`): criativo bom é intencional, criativo genial é testado com dado.
- Ângulo é a lente da comunicação e se escolhe pela pesquisa de público, não pelo gosto; um ângulo novo por criativo de teste. Mecanismo único do problema = causa raiz + inimigo comum.
- Defina antes o que é "criativo validado" (retorno, dias estáveis, valor investido; para WhatsApp, custo por conversa e por venda). Escala não é aumentar orçamento.
- Variação é ângulo vezes formato (ex.: 8 ângulos x 12 formatos), não só trocar gancho ou corpo. Formato nativo da plataforma vence o produzido. Planeje 70% modelando estrutura do que já funciona e 30% novo.
- Trocar ângulo não é trocar público: o público é o mesmo e se fala com subgrupos cada vez mais específicos.
- Conflito é o gatilho mais forte: use com pontaria, contra uma prática do mercado, sem atacar pessoa ou marca.

## Copy e oferta
- Gancho de curiosidade ganha de gancho de oferta. Ex.: "Não compre lembrancinha de Natal antes de ver o que acontece quando você abre este papel" prende mais que "Quer uma lembrancinha barata?".
- Dê nome ao método, fácil de falar em voz alta (ex.: "Cartão Dobrável de Fé", "salada no pote em camadas"). Nome difícil trava a locução ("Salada Selada" tropeçava).
- Ancoragem com conta verificável: R$ 10 por 140 cartinhas dá menos de R$ 0,08 cada. Só use número que você consegue provar.
- Inversão de risco: "só pague depois de receber" derruba a objeção principal. Só prometa se for verdade na operação.
- Urgência só se for real. "Natal está chegando" vale; "é nesta semana" não, se não for.
- Meta: sem atribuir condição pessoal ao espectador (fé, saúde, corpo), sem promessa de resultado, sem antes/depois enganoso, sem logo ou personagem de terceiros.
- Ao usar um conselho de copy (pessoa, grupo ou IA), critique a resposta: nota que a própria IA se dá não vale, e ela inventa fatos (preço de loja, "menos de 1 minuto"). Corte tudo que você não consegue provar.
- Headline do topo igual à do criativo escalado que você quer superar. Headline fraca derruba um bom roteiro.

## Voz
- Use `pt-BR-FranciscaNeural` (feminina) ou `pt-BR-AntonioNeural` (masculina). A Thalita é multilíngue e escorrega para sotaque espanhol.
- Gere frase por frase e grave o tempo real de cada uma (`fala.json`): a legenda e as animações se amarram às palavras, e trocar a voz refaz só esse passo.
- Roteiro de 20 a 25 s cabe em cerca de 5 frases. Se passar, aumente um pouco a `rate` em vez de cortar sentido.
- Voz mais natural: ElevenLabs grátis tem 10 mil caracteres por mês (uns 25 criativos de 400 caracteres de fala). Use com moderação.

## Imagem e vídeo
- Imagens que a IA desenha saem feias. Regra do projeto: procurar imagens e clipes reais em banco gratuito (Mixkit tem licença gratuita comercial) e só montar, animar e escrever em cima.
- Pexels, Pixabay e Unsplash costumam bloquear download por servidor; baixe no navegador e coloque na pasta. YouTube pede login. Nunca use cookie ou contorno.
- O clipe do produto real rende mais que mockup ou banner da página de oferta.
- Clipe curto vira câmera lenta leve (até 2x); evite quadro branco no início ou fim (ajuste `s`).
- Legenda queimada num clipe: não cubra com barra preta (fica feio e ocupa tela). Apague com `ad_limpar_legenda.py` (máscara por cor + inpaint do OpenCV, 19x19 e raio 5) e ponha legenda própria grande.

## Legenda, texto e layout
- Legenda grande, palavra por palavra: Poppins Bold 112 a 124 px em 1080x1920, contorno grosso, destaque dourado nas palavras de venda. Texto pequeno na tela do celular não se lê.
- Mantenha livres os 10% de cima e de baixo (os apps cobrem essas faixas). Título começa em y 200, legenda termina antes de y 1700.
- Grafismos sobrepostos viram bagunça: o montador avisa; termine um antes de começar o outro.
- Eventos de legenda que se sobrepõem empilham duas linhas: corte o fim de cada um no início do próximo.
- Cartas que caem pela tela não devem passar por cima do título no momento em que ele aparece. Deixe o título entrar só quando as cartas pousarem.

## Áudio e exportação
- Volume final entre -16 e -15 LUFS (`loudnorm`). Música baixa (cerca de 55%) por baixo da voz.
- Trilha sintética simples (caixa de música) evita direito autoral quando a melodia é de domínio público ("Noite Feliz"). Para trilha pronta, use Mixkit Music e registre a origem.
- Envie sempre a versão leve (720x1280, crf 27): fica entre 4 e 10 MB. O arquivo cheio só se pedirem.

## Fluxo de trabalho que economiza tempo
- Peça aprovação de 3 a 4 quadros antes de renderizar o vídeo inteiro.
- Renderize quadros soltos (`motion_cartinhas.py ... quadros t1 t2 t3`) para ajustar posições e tempos; o vídeo inteiro leva cerca de 2 minutos.
- Monte uma folha de contato dos clipes (`ad_clips.py folha`) e escolha olhando, não pelo nome do arquivo.
- Cada criativo novo: copie o `modelo`, troque roteiro e clipes, rode `ad.sh`. Não reescreva script.

## Limitações conhecidas
- A voz é sintética; locução humana faz diferença em conversão. A edição lê `voz.mp3` e `fala.json`, então dá para trocar depois.
- `bg_natal.py` recria o fundo de forma aproximada (o vídeo do exemplo usou uma versão feita à mão); há uma emenda leve perto da vela. Se incomodar, use só flocos e poeira.
- Os exemplos `saladas_v2` dependem de clipes que não estão no repositório (foram do dono do produto); use-os só como modelo de receita.
- Parecer anúncio derruba a atenção: UGC e POV (cara de orgânico) ganham de estúdio e motion graphics. O fechamento mantém a voz do corpo, sem virar leilão de preço.
- Formatos de alta performance (UGC, depoimento, react, POV, podcast, carro, notícia, antes e depois, headline, satisfatório): sem pessoa na tela, comece por notícia, headline estática e satisfatório com clipes reais. Se UGC não converte, revise realismo, edição e combinação com o ângulo antes de culpar o formato.
- Detalhe pequeno no gancho pode dobrar a taxa de gancho; teste uma variável por vez.
- Em funil de x1 o produto é o mecanismo: pode falar do produto e do preço no criativo, sem quebrar a voz do corpo. Ângulo e formato se aplicam no criativo, depois de olhar os concorrentes realmente escalados.
- Gancho = 4 famílias (visual, copy, emocional, crazy); fórmula simples: ângulo + emoção. Taxa de gancho é a primeira métrica a olhar, antes do CPA. Criativo fraco: olhe o gancho primeiro.
- Taxa de gancho é métrica personalizada no gerenciador (vídeo de 3 s dividido por impressões). Compare criativos entre si; não existe faixa mágica. Rastreio por UTM mede; rastreamento avançado devolve dados do comprador à campanha.
