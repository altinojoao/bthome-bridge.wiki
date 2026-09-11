# Localização e mapa de trajeto

Dois mecanismos independentes, cada um opt-in por comando.

## Marcadores `{lat}`/`{lon}` nas ações

Ative **Incluir localização** num comando para os marcadores `{lat}` e `{lon}` passarem a ter valor real nas ações desse comando. Sem isto ativado, os marcadores ficam vazios.

A app pede a permissão de localização em runtime na primeira vez — nunca no arranque.

## Modo trajeto por beacon

Ative **Modo trajeto por beacon** para a app gravar um ponto GPS sempre que recebe um anúncio Bluetooth do comando (não só em cliques), respeitando o intervalo mínimo configurado entre pontos.

**Intervalo:** por omissão 5 segundos. A 30 km/h grava ~12 pontos por rota de 500 m — suficiente para o algoritmo de deteção funcionar. Reduza para 3 s em percursos muito curtos a alta velocidade; aumente para 30 s se quiser poupar bateria em percursos longos e lentos.

**GPS adaptativo:** enquanto o modo trajeto está activo, o GPS ajusta-se automaticamente ao estado de movimento detectado pelo RSSI do próprio beacon (que já está sempre disponível, sem custo adicional):

| Estado | Indicador | GPS |
|---|---|---|
| Em movimento | RSSI varia ≥ 3 dBm em 60 s | 1 s — máxima precisão |
| Parado recente | RSSI estável há < 5 min | 30 s — mantém aquecido |
| Parado longo | RSSI estável há ≥ 5 min | Desligado |

Ao primeiro sinal de movimento, o GPS relliga automaticamente antes de precisar de gravar o próximo ponto. Poupança típica: ~95 % do consumo GPS face ao modo contínuo permanente.

## Múltiplos beacons por percurso

É possível associar **vários beacons** a um cenário de trajeto — cada um contribui com os seus pontos GPS para o histórico combinado. Útil quando um único beacon pode não estar em alcance durante todo o percurso.

## O mapa

O botão 🗺️ abre um mapa (OpenStreetMap) com o trajeto de todos os comandos que tenham pontos guardados. Cada **clique** registado aparece com um marcador de gota — distinto dos pontos do beacon, que só desenham a linha do trajeto.

Tocar num marcador de clique mostra o nome do comando, data/hora e coordenadas (link para app de mapas externa).

**Filtro "Ver apenas a última viagem":** toggle no topo do mapa — oculta viagens anteriores e mostra só a mais recente.

**Limpar:** botão por comando, apaga o histórico desse comando (não afeta os outros).

## Limpeza automática

O histórico guarda os últimos 30 dias ou os últimos 500 pontos por comando (o que atingir primeiro). Pontos mais antigos são descartados automaticamente.

## Precisão

A localização vem do GPS ou provedor de rede do telemóvel. A precisão reflecte a do telemóvel no momento da gravação — tipicamente 5–15 m em campo aberto, 15–40 m em zona urbana com edifícios (multipath). O beacon Bluetooth não tem GPS.
