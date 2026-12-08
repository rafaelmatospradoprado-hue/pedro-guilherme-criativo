# Guerra pela atenção: o método do gancho

Síntese própria de uma aula de mentoria sobre criativo, adaptada para a fábrica. Está em construção: entram novas partes conforme as aulas são transcritas (veja "Falta chegar" no fim).

Marcas: ✔ ensinado na aula · 🧪 número ou afirmação da aula sem prova aqui (trate como heurística, não como ciência) · ⚠ cuidado.

## 1. A ideia central
- ✔ O criativo não compete com outros anúncios. Compete com tudo que é mais interessante do que ser vendido: vídeo de gatinho, humor, comida, mensagem no WhatsApp.
- ✔ Por isso o criativo não vende. Ele **compra uns 3 segundos de atenção** e empurra a pessoa para a próxima etapa (página, VSL, quiz, WhatsApp). Quem tenta vender tudo no criativo não vende nada.
- ✔ A cadeia é: interromper, parar, clicar, só então o produto importa. Se o gancho não interrompe, o resto não roda. Melhor oferta do mundo vezes zero de atenção é zero.
- ✔ O criativo é a porta. O CTA diz com clareza o que a pessoa vai encontrar depois do clique.
- ✔ Sem placa, o trem não para, e não serve qualquer placa. A placa tem de ser diferente e relevante para quem está passando.

## 2. As 3 perguntas silenciosas do cérebro
🧪 No feed o cérebro decide em milissegundos se vale acordar, fazendo três perguntas sem você notar:
1. **Isso é perigoso para mim?** Na prática: parece golpe? Lembra algo que a pessoa já viu e que não deu certo?
2. **Isso é importante para mim?** Tem a ver com a minha vida?
3. **Isso me dá prazer?** Tem recompensa, curiosidade, dopamina?

Regra da aula: o primeiro segundo precisa cravar "sim" em pelo menos uma, e o ideal é encaixar em duas das três. Se as três respostas forem "não", o dedo continua rolando.

Tradução para a fábrica:
- Evite o visual e a frase que o público associa a golpe, a "renda extra milagrosa" ou a produto que ele já comprou e não resolveu. Isso depende da **pesquisa de mercado** (o que ele já viu e comprou).
- ⚠ Quando o gancho falar da dor, descreva a situação ("quando a manhã começa já cansada"), não afirme que o espectador tem a condição ("você está acima do peso"). Regra de compliance do projeto.

## 3. As portas que fazem parar o scroll
- **Contraste visual** ✔: o cérebro percebe o diferente antes de entender o que é. Primeiro quadro que destoa do feed: cor, movimento, algo fora do lugar. Criativo bom costuma ser o "feio" e diferente, não o bonito e polido. Se não converte, não adianta deixar rodando só porque ficou bonito. Em imagem estática é mais difícil, porque tudo precisa caber num quadro só.
- **Curiosidade** ✔: o cérebro não gosta de lacuna de informação. Abra um loop e não feche no gancho. Enquanto o buraco não for tampado, a pessoa fica.
- **Conexão** e **conflito**: faltam chegar.

## 4. Gancho em 3 camadas
Quem escreve só a frase do gancho erra, porque ignora as camadas:
1. **Visual (travar)**: o que aparece no primeiro 1 segundo (e nos primeiros 0,3 s). É o que para o dedo.
2. **Copy (entender)**: a frase que dá sentido ao que parou a pessoa. Só vale se ela parou antes.
3. **Ponte (prender)**: abre o loop no fim do gancho e leva ao corpo. A resposta só vem lá na frente.

✔ Quem escreve a copy descreve o visual do primeiro segundo para o editor. O editor não sabe o que o público sente. Na fábrica isso vira o campo `visual_do_gancho` do roteiro (item 7).

## 5. Loops no corpo
- ✔ Abra vários loops ao longo do corpo, de forma fluida e ligada ao assunto, e feche só perto do fim. Isso aumenta a retenção e deixa o público mais qualificado quando chega na página.
- ✔ Perguntas paradoxais funcionam melhor na ponte e no corpo do que no gancho. O gancho existe para fazer parar.
- ⚠ Nunca prometa o que o loop não entrega. Loop que não fecha vira clickbait e queima a confiança.

## 6. Pesquisa antes de escrever
- ✔ A pergunta que muda o criativo: **se eu pudesse ler a mente do público por 5 segundos, o que faria essa pessoa parar tudo?** Comece por essa resposta, não pela mensagem que você quer passar.
- ✔ Pesquisa de **público** (dores, medos, cenários, palavras) e de **mercado** (que ofertas ele já comprou, que padrões já viu). A segunda mostra o que evitar.
- ✔ Aprenda gancho por etapas: ganchos mais escalados do nicho, fórmulas de gancho, ganchos virais no orgânico (que não parecem venda). Não escreva o criativo inteiro antes de dominar o gancho.
- 🧪 Não existe duração ideal do criativo. Teste.

## 7. Como a fábrica usa isso

**Briefing** (`FABRICA_DE_CRIATIVOS.md`, etapa 1): acrescente duas perguntas: (a) o que o público já comprou e viu que o deixa desconfiado? (b) qual cena ou frase faria essa pessoa parar tudo?

**Roteiro**: use os blocos `gancho`, `ponte`, `corpo`, `cta` em `examples/ads/<nome>_fala.json`. No topo do roteiro escreva, em uma linha cada:
- `visual_do_gancho`: o que aparece em 0 a 1 s e por que contrasta com o feed.
- `pergunta_do_cerebro`: qual das 3 perguntas o gancho responde com "sim".
- `loop`: o que fica em aberto e em que frase fecha.
- `depois_do_clique`: o que a pessoa vai ver (o CTA diz isso).

**Materiais**: escolha o **primeiro clipe** só para contrastar com o feed (movimento, cor, algo inesperado), depois o resto. Na folha de contato (`ad_clips.py folha`), pergunte: este quadro pararia o dedo?

**Montagem**: o gancho tem de estar na tela já no quadro 1. Legenda grande desde a primeira palavra.

**Conferência**: antes de aprovar, extraia os quadros do gancho do vídeo pronto:
```
ffmpeg -ss 0.3 -i criativo_leve.mp4 -frames:v 1 q_0_3.png
ffmpeg -ss 1 -i criativo_leve.mp4 -frames:v 1 q_1.png
ffmpeg -ss 3 -i criativo_leve.mp4 -frames:v 1 q_3.png
```
Olhe os três lado a lado, no tamanho do celular.

**Testes de gancho**: para testar ganchos mantendo o corpo, copie `<nome>_fala.json` e `<nome>.json` para `<nome>_g2`, troque só o bloco `gancho` (fala e clipe) e rode `bash scripts/ad.sh <nome>_g2`. Um criativo, uma ideia; uma variável por vez.

**Depois de publicar**: leia a taxa de gancho (visualizações de 3 segundos divididas por impressões, como o gerenciador mostra). Se for baixa, o problema é o gancho, não a oferta. Troque o gancho e mantenha o resto.

**Conselho (NotebookLM)**: use o prompt "Gancho em 3 camadas" de `CONSELHO_NOTEBOOKLM.md`. Continue criticando a resposta: o conselho inventa fatos.

## 8. Checklist do gancho (responda sim ou não)
1. O primeiro quadro é diferente do que o feed mostra?
2. Entendo em menos de 1 segundo do que se trata?
3. Responde "sim" a pelo menos uma das 3 perguntas, e de preferência a duas?
4. Não lembra golpe nem promessa que o público já viu e não acreditou?
5. Fala da situação do público, sem afirmar condição pessoal?
6. Abre um loop que o corpo realmente fecha?
7. Há uma única ideia?
8. O texto da tela é grande o bastante para ler no celular e fica fora das faixas de 10% do topo e da base?
9. O CTA diz o que vem depois do clique?
10. Nada no roteiro vende a oferta inteira antes da hora?

## Falta chegar
Conexão e conflito como portas; o corpo (estrutura e provas); o CTA em detalhe; o exemplo prático de decupagem linha por linha que o professor prometeu mostrar numa próxima aula. Quando chegar, entra aqui.
