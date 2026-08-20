# Ativar um cenário Shelly

## O endereço

```
https://shelly-XX-eu.shelly.cloud/scene/manual_run?id=SCENE_ID&auth_key=YOUR_AUTH_KEY
```

Método **GET**.

- **`shelly-XX-eu...`** — endereço do seu servidor. Está na app Shelly, em
  Definições de utilizador → Authorization cloud key.
- **`auth_key`** — a chave ao lado do endereço do servidor, no mesmo ecrã.
- **`id`** — o ID do cenário. Abra o cenário para edição em
  [control.shelly.cloud](https://control.shelly.cloud) e leia-o na barra de
  endereço.

Este endpoint **não está documentado** pela Shelly — foi encontrado por
observação do tráfego da app oficial. Pode mudar sem aviso.

## Sobre a auth key

Dá controlo total da conta. **Não pode ser revogada individualmente** — a
única forma de a invalidar é mudar a palavra-passe da conta, o que gera uma
chave nova e obriga a atualizar o endereço na app.

Não a partilhe, não a deixe visível em capturas de ecrã.

## Porque não precisa de gateway físico

O GET não passa pelo sistema de eventos BLU da Shelly — vai diretamente à
cloud a pedir "executa o cenário X". A cloud verifica a auth key e executa;
não pergunta de onde veio o pedido nem que dispositivo o originou.

Nesse momento o comando BLU é irrelevante para a cloud, que nem sabe que ele
existe. O comando só interessa deste lado: é o que faz a app disparar o
pedido.

## Quem distingue o tipo de clique

**É a app, não a cloud.** Ao descodificar a trama, a app sabe se foi clique
simples, duplo, triplo ou longo, e cada um tem o seu próprio campo de
endereço na configuração, apontado a um ID de cenário diferente.

O pedido `manual_run` que chega à cloud não transporta essa informação —
apenas o ID do cenário a correr. O `manual_run` ignora quaisquer gatilhos que
o cenário tenha configurado; um cenário sem gatilho nenhum funciona da mesma
forma.

Por isso, para ter comportamentos diferentes por tipo de clique, são
precisos **vários cenários**, um por ID — não um único cenário que reconheça
o tipo de clique. A distinção acontece antes de sair do telemóvel.

## Testar

Cole o endereço completo no browser do telemóvel antes de o pôr na app. Se o
cenário disparar, o endereço está correto e qualquer falha posterior é da
configuração da app, não do endereço.
