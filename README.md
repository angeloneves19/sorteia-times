# Sorteio de Times

Pagina unica, sem servidor e sem internet depois de aberta. Cola a lista do grupo,
sorteia os times e cronometra a partida.

Abre o arquivo `dist/index.html` no navegador e ja funciona. Nao precisa instalar
nada para usar, so para desenvolver.

## O que ela faz

Na aba Times tu cola a mensagem inteira do grupo do jeito que ela vem, com emoji,
horario, local e aviso. O parser entende as secoes Goleiros, Atletas de Linha,
Suplentes e Fora, e quem esta em Fora nao entra no sorteio. O que foi descartado
aparece num painel de linhas ignoradas para tu conferir.

Tu escolhe quantos times e quantos jogam na linha por time. O goleiro nao entra
nessa conta. Quem passar do numero vira reserva do proprio time, que e quem
cronometra e entra depois.

Cada sorteio mostra um codigo. Mesma lista e mesmo codigo dao o mesmo resultado,
entao da para provar que ninguem armou os times. Se tu editar na mao depois, o
codigo some e a pagina passa a dizer que foi ajustado manualmente.

Na aba Tempo tem o cronometro da partida, com alarme sonoro, vibracao e aviso em
faixa vermelha no topo da tela.

## Estrutura

```
src/core.js        logica pura, sem DOM (parser, sorteio, edicao, cronometro)
src/template.html  a pagina, com o marcador /*__CORE__*/
build.js           injeta o core no template e gera dist/index.html
dist/index.html    o arquivo final, unico, pronto para abrir
test/core.test.js  testes da logica pura
test/ui.test.js    testes de fumaca na pagina construida, com jsdom
```

O core e injetado no HTML pelo build, entao o codigo que roda no navegador e
exatamente o mesmo que passou nos testes. Nao edita `dist/index.html` na mao,
porque o proximo build sobrescreve.

## Como desenvolver

```bash
npm install
npm run check
```

O `check` roda o build e os 119 testes. O build se recusa a gerar o arquivo se
encontrar cor hexadecimal invalida no CSS, variavel CSS usada mas nao declarada,
id usado no JavaScript que nao existe no HTML ou tag principal desbalanceada.

## Decisoes que valem explicar

**O parser e maquina de estado, nao linha solta.** A mensagem do grupo tem
cabecalho de secao que vale para as linhas abaixo. Sem isso, um `Fora:` seguido
de tres nomes escala justamente quem avisou que nao vai jogar.

**O sorteio usa Fisher-Yates com gerador semeado.** Nada de
`sort(() => Math.random() - 0.5)`, que e enviesado e ainda depende do algoritmo
de ordenacao do motor. A semente vem do `crypto` do navegador, entao o resultado
e imprevisivel, mas fica registrada para conferir depois.

**Cada jogador vai para o time mais vazio, e os goleiros tambem sao sorteados.**
Rodizio simples por `i % n` desequilibra quando ha menos goleiros que times, e
distribuir goleiro em ordem faz os ultimos times nunca terem um.

**O cronometro nao conta ticks.** Ele guarda o instante em que a partida acaba e
calcula a diferenca ate la. `setInterval` atrasa quando a tela do celular apaga
ou a aba vai para segundo plano, entao dez minutos marcados virariam doze reais.
Tambem tem teto contra o relogio do aparelho ser ajustado para tras.

**O alarme tem duas camadas.** A pagina dispara o som quando percebe o fim, e os
bipes tambem sao agendados no relogio do Web Audio no momento em que a contagem
comeca, o que faz o apito sair em parte dos casos em que o navegador congelou a
pagina. Nenhuma das duas e garantida com a tela apagada, entao o jeito certo de
usar e deixar a tela ligada durante a partida.

## Limitacoes conhecidas

Nome com barra, como `Junior/ Eduardo`, fica como um nome so. Separar na barra
poderia inventar um jogador que nao existe, entao preferi deixar editavel com um
toque no nome.

A trava que mantem a tela acesa costuma ser negada quando a pagina roda embutida
em outra, entao nao da para contar com ela.

O botao de compartilhar so aparece onde o navegador oferece compartilhamento
nativo, normalmente no celular. No computador fica so o copiar.
