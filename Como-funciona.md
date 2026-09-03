# Como funciona

## 1. O comando emite

Ao carregar no botão, ele transmite um pacote Bluetooth em difusão — não
estabelece ligação com ninguém. O formato é BTHome v2, um padrão aberto, sete
bytes:

```
40   00 23   01 64   3A 01
|    |       |       |
|    |       |       +-- 0x3A botão, 0x01 = clique simples
|    |       +---------- 0x01 bateria, 0x64 = 100 %
|    +------------------ 0x00 ID de pacote, 0x23 = 35
+----------------------- cabeçalho: bit 0 encriptação, bits 5-7 versão
```

Sem encriptação por omissão — se o comando tiver "Segurança / conexão
Bluetooth segura" ativada na app Shelly, o corpo da trama vem cifrado em
AES-128-CCM, e a app só o consegue ler se lhe for dada a chave manualmente
(ver [Perguntas frequentes](Perguntas-frequentes)). Como o botão não sabe se alguém o ouviu, repete
o mesmo pacote cerca de vinte vezes ao longo de um ou dois segundos.

## 2. O telemóvel ouve

O `BluetoothLeScanner` do Android aceita um `PendingIntent` em vez de um
callback ativo. O registo fica guardado no subsistema Bluetooth do sistema
operativo, não dentro da app — é o próprio Android que acorda o processo
quando chega um anúncio correspondente.

Por isso funciona com a app fechada e o ecrã apagado. Um `ScanFilter` é
obrigatório neste modo; aqui filtra pelo service data BTHome (`0xFCD2`) e
pelo endereço do comando.

## 3. A app distingue clique de eco

O ID de pacote (objeto `0x00`) mantém-se constante em todas as repetições do
mesmo clique e só muda no clique seguinte. A app compara com o último que
viu; se for igual, ignora.

Esse último ID é guardado em disco, não em memória — o Android mata e
reinicia o processo entre cliques, e a memória não sobreviveria a isso.

## 4. A app dispara o pedido

Identificado o tipo de clique (simples, duplo, triplo, longo), a app consulta
o endereço configurado para esse tipo e faz o pedido HTTP — GET ou POST,
conforme escolhido. Usa a rede que o telemóvel tiver disponível, wi-fi ou
dados móveis.

Se o comando tiver "Incluir localização" ativado, a app pede a posição atual
do telemóvel antes de montar o pedido, preenchendo `{lat}`/`{lon}` — ver
[Localização e mapa de trajeto](Localização-e-mapa-de-trajeto).

Ver [Ativar um cenário Shelly](Ativar-um-cenário-Shelly) para o caso mais
comum de destino.
