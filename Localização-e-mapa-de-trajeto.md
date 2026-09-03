# Localização e mapa de trajeto

A app pode incluir a localização atual do telemóvel nas ações de um
comando, e manter um histórico de trajeto visível num mapa — dois
mecanismos independentes, cada um opt-in por comando.

## Marcadores `{lat}`/`{lon}` nas ações

Ative "Incluir localização" num comando para os marcadores `{lat}` e
`{lon}` passarem a ter valor real nas ações desse comando (URL, ntfy).
Sem isto ativado, os marcadores ficam vazios.

A app pede a permissão de localização em runtime, só na primeira vez
que ativar isto — nunca no arranque, mesmo que nunca venha a usar esta
funcionalidade.

## Modo trajeto por beacon

Opt-in **separado** do anterior: grava um ponto no histórico de
trajeto do comando sempre que chega um anúncio Bluetooth dele — não só
em cliques —, com um intervalo mínimo configurável entre pontos
gravados (para não encher o histórico com pontos praticamente
idênticos). Requer que o comando tenha o modo beacon ativado (o mesmo
requisito do [alarme de fora de alcance](Alarme-de-fora-de-alcance)).

Os dois opt-ins são independentes: pode ativar só um, os dois, ou
nenhum, por comando.

## O mapa

O botão 🗺️ no topo abre um mapa (OpenStreetMap) com o trajeto de todos
os comandos que tenham pontos guardados, sobrepostos, cada um com uma
cor própria.

Cada **clique** registado aparece com o seu próprio marcador em forma
de gota — distinto dos pontos do beacon, que só desenham a linha do
trajeto. Tocar num marcador de clique mostra:

- Nome do comando
- Data e hora do clique
- As coordenadas, como link que abre a localização numa app de mapas
  externa à escolha (Google Maps, Waze, ou outra que tenha instalada)

Por baixo do mapa, um botão "Limpar" por comando apaga o histórico de
trajeto desse comando (não afeta os outros).

## Limpeza automática

O histórico de trajeto guarda só os últimos 30 dias — pontos mais
antigos são descartados automaticamente a cada novo ponto gravado, sem
precisar de ação manual.

## Precisão

A localização vem do provedor de GPS ou de rede do telemóvel, o que
estiver disponível mais rapidamente — não é combinada com nenhum dado
do próprio comando Bluetooth, que não tem GPS. A precisão reflete a do
telemóvel no momento do clique ou anúncio, não a do comando em si.
