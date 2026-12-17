# Black Bird · loja

Este é o repositório **público** do site do ateliê. Ele guarda só o que o
visitante precisa para ver as peças e comprar:

- `index.html` — a loja.
- `painel/index.html` — o painel do ateliê (abre com senha).
- `studio/index.html` — o Studio, para entrar de qualquer aparelho. É o destino
  do link **Painel do ateliê** no pé da loja. Ele não guarda dado dentro do
  arquivo: mostra o que estiver no aparelho e o que vier da central. Desde a
  rodada p322s o **Publicar**, dentro do Studio, grava este arquivo junto com a
  loja e o painel — não é preciso subir nada à mão.
- `app.html` — a porta de entrada do celular; mostra o logo e abre a loja.
- `manifest.json` — o nome e o ícone que o celular usa ao instalar.
- `ico-192.png`, `ico-512.png` — os ícones.
- `fotos/` — as fotos das peças, uma por arquivo (`peça-0.jpg` é a principal).
  Quem envia é o Studio, no botão **Subir as fotos** em Ajustes → GitHub. O
  `fotos/LEIA-ME.txt` segura a pasta vazia, com um texto dentro explicando.

Nenhum arquivo daqui começa com ponto, e isso é de propósito: o GitHub marca
esse tipo de arquivo como oculto (*This file is hidden*) e o arrasto pelo
navegador não os leva. Para segurar pastas vazias, cada uma tem um
`LEIA-ME.txt` no lugar do antigo `.gitkeep`. O `.nojekyll` também não é
necessário: a loja não tem nada que o processador do GitHub precise pular.

## Como este repositório é atualizado

Quem escreve aqui é o **Black Bird Studio**, no botão **Publicar**. Ele monta a
loja, confere se não há segredo no arquivo e sobe a versão nova. Não edite
`index.html` à mão: a próxima publicação apaga.

## Na primeira vez

O `index.html` que veio junto é uma **amostra**: traz quatro peças de exemplo,
sem preço e com um desenho no lugar da foto, só para a loja ficar de pé antes de
ligar a central. Na primeira vez que você usar **Publicar** no Studio, ele é
trocado inteiro pelas suas peças de verdade. Se quiser ver a loja vazia, é só
apagar as peças no Studio e publicar de novo.

## O que nunca entra aqui

Token do GitHub, token do Mercado Pago, senha do painel, senha da central,
dados de cliente. Este repositório é público: qualquer pessoa lê o que está
aqui. Os dados das clientes ficam no repositório **privado** do cofre.

## Endereços

- Loja: `https://blackbirdtextil.github.io/site/`
- Atalho do celular: `https://blackbirdtextil.github.io/site/app.html`
- Painel: `https://blackbirdtextil.github.io/site/painel/index.html`