# Limitações

## Só Android

O iOS bloqueia o scan em segundo plano de anúncios Bluetooth não
conectáveis, em qualquer app ou navegador. Não há forma de portar esta
abordagem — um gateway em iOS teria de ficar sempre em primeiro plano, o
que na prática inviabiliza o uso normal do telemóvel.

## APK de depuração

O `.apk` disponibilizado é assinado com a chave de debug do projeto, não
com uma chave de produção. Serve para uso pessoal; não está preparado
para a Play Store.

## Custo de bateria

Usa `SCAN_MODE_LOW_LATENCY` para não perder cliques — é o modo de scan
Bluetooth mais caro do Android. Não há forma de o desligar sem arriscar
perder cliques enquanto a app não está em primeiro plano.

## Comandos com encriptação exigem a chave manualmente

A app decifra tramas AES-128-CCM, mas só se a chave de 32 caracteres hex
for introduzida manualmente em cada comando — a Shelly não a expõe pela
app normal, só por ferramentas de debug BLE. Sem essa chave, as tramas
desse comando são descartadas silenciosamente.

## Alarme de fora de alcance depende do modo beacon

Sem o comando ter o modo beacon ativado, o único sinal possível é o
próprio clique — não há forma de a app distinguir "fora de alcance" de
"simplesmente não foi premido" nesse caso.

## Localização é do telemóvel, não do comando

Os marcadores `{lat}`/`{lon}` e o mapa de trajeto usam a posição do
telemóvel no momento do clique ou anúncio — o comando Bluetooth em si
não tem GPS. Se o telemóvel não estiver junto ao comando nesse
instante, a localização registada é a do telemóvel, não a do botão.

O mapa (tiles OpenStreetMap) precisa de rede para ser desenhado, mesmo
que a app em si não dependa de rede para abrir — só os marcadores já
registados aparecem sem rede, sobre um fundo em branco.

## Não substitui um gateway fixo

Para sensores e comandos que ficam sempre em casa, um dispositivo
Shelly Plus/Pro/Gen3 ou a dongle BLU Gateway continuam a ser a resposta
mais simples e sem depender da bateria/presença do telemóvel. Este
projeto serve especificamente dispositivos BLU que andam consigo, fora
do alcance de um gateway fixo.

## `manual_run` não aceita parâmetros

O endpoint de cenário (ver [Ativar um cenário Shelly](Ativar-um-cenário-Shelly))
só recebe o ID do cenário a correr — não é possível passar dados
adicionais nesse pedido. Para comportamentos diferentes por tipo de
clique são precisos vários cenários, um por ID.
