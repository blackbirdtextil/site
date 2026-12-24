# Black Bird · loja

Este é o repositório **público** do site do ateliê. Ele guarda só o que o
visitante precisa para ver as peças e comprar:

- `loja/index.html` — a loja. É a vitrine.
- `index.html` — só o endereço curto do site: abre e manda para `loja/`. Existe
  para o link antigo não morrer.
- `studio/index.html` — o Studio, o painel completo do ateliê. É por aqui que
  se trabalha. Abre de qualquer aparelho. Ele não guarda dado dentro do
  arquivo: mostra o que estiver no aparelho e o que vier da central. O botão
  **Publicar**, dentro do Studio, grava este arquivo junto com a loja — não é
  preciso subir nada à mão. Desde o p468 a loja **não** tem link para ele: a
  vitrine não mostra o painel a quem só quer comprar. Quem é do ateliê abre
  pelo endereço, ou pelo arquivo no computador.
- `studio/Black-Bird-Configurar.html` — a página da **primeira configuração**,
  em cinco passos: o cofre do GitHub, a central, as contas, a loja no ar e o
  resumo. Cada passo é testado antes de liberar o seguinte. Ela só abre pelo
  botão **Abrir a primeira configuração**, dentro da aba **Conexões** do
  Studio, e pede a senha da central; a loja não tem link para ela. Não guarda
  chave nem senha: no aparelho ficam só o repositório, o site, o endereço da
  central e o passo em que parou.
- `studio/Black-Bird-Guia-de-Bolso.html` — o **guia de bolso** do ateliê: uma
  folha só, em letra grande, com onde fica cada coisa no Studio e na Loja e o
  que apertar quando algo dá errado. Abre no celular sem internet e imprime em
  uma folha A4. Só o Studio tem o botão que o abre (aba **Conexões**); a loja
  não tem link para ele. Não guarda dado nenhum — é só papel de ateliê.
- `studio/Black-Bird-Imprimir.html` — o **caderno de imprimir**: vinte e uma
  páginas A4 com as telas do Studio desenhadas, o guia de bolso na frente e a
  capa com o sumário. Para imprimir e deixar ao lado do balcão. Abre pelo
  Studio, aba **Conexões**, painel **Papel para imprimir**. É papel: não tem
  script, não lê dado do ateliê e não guarda nada.
- `studio/Black-Bird-Imprimir-Guia.html` — só o guia de bolso, em duas páginas
  A4 (frente e verso), para quando o caderno inteiro não é preciso. Abre no
  mesmo painel.
- `app.html` — a porta de entrada do celular; mostra o logo e abre a loja.
- `manifest.json` — o nome, o ícone e o ponto de partida que o celular usa ao
  instalar.
- `ico-192.png`, `ico-512.png` — os ícones.
- `fotos/` — as fotos das peças, uma por arquivo (`peça-0.jpg` é a principal).
  Quem envia é o Studio, no botão **Subir as fotos** em Ajustes → GitHub. O
  `fotos/LEIA-ME.txt` segura a pasta vazia, com um texto dentro explicando.

Cada arquivo diz o que é. No primeiro comentário, no `data-blackbird` do
`<html>` e numa meta `blackbird-papel` aparecem os papéis: `loja`, `studio`,
`redireciona-loja`.

Nenhum arquivo daqui começa com ponto, e isso é de propósito: o GitHub marca
esse tipo de arquivo como oculto (*This file is hidden*) e o arrasto pelo
navegador não os leva. Para segurar pastas vazias, cada uma tem um
`LEIA-ME.txt` no lugar do antigo `.gitkeep`. O `.nojekyll` também não é
necessário: a loja não tem nada que o processador do GitHub precise pular.

## Como este repositório é atualizado

Quem escreve aqui é o **Black Bird Studio**, no botão **Publicar**. Ele monta a
loja, confere se não há segredo no arquivo e sobe a versão nova, junto com o
`index.html` da raiz. Não edite esses arquivos à mão: a próxima publicação
apaga.

## Na primeira vez

O `loja/index.html` que veio junto é só a **moldura** da loja: nenhuma peça,
nenhum endereço de central. Quem preenche é o **Publicar**, dentro do Studio,
que monta o arquivo inteiro com as suas peças e manda por cima deste. Até lá, a
página mostra “A vitrine ainda não foi publicada pelo Studio”.

Se por algum motivo a loja publicada ficar sem o endereço da central, ela não
pede a prateleira e fica vazia. Nesse caso o Publicar grava também
`loja/central.json`, com o mesmo endereço que já vai dentro do HTML, e a loja
lê esse arquivo sozinha ao abrir.

## O que nunca entra aqui

Token do GitHub, token do Mercado Pago, senha da central, dados de cliente. Este repositório é público: qualquer pessoa lê o que está
aqui. Os dados das clientes ficam no repositório **privado** do cofre.

## Endereços

- Loja: `https://blackbirdtextil.github.io/site/loja/`
- Endereço curto (cai na loja): `https://blackbirdtextil.github.io/site/`
- Atalho do celular: `https://blackbirdtextil.github.io/site/app.html`

O Studio fica na pasta `studio/` do mesmo site. Ele não está escrito aqui de
propósito, e a loja não leva até ele: só chega quem cola o endereço ou abre o
arquivo do computador.
