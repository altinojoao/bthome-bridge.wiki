Welcome to the bthome-bridge wiki!

# bthome-bridge

Telemóvel Android como gateway BLE para um comando Shelly BLU, sem a dongle
USB e sem nenhum dispositivo Shelly por perto.

## Páginas

- **[Como funciona](Como-funciona)** — o percurso completo, do clique ao pedido HTTP
- **[Instalação](Instalação)** — descarregar, instalar, configurar a bateria
- **[Ativar um cenário Shelly](Ativar-um-cenário-Shelly)** — o endpoint `manual_run` e porque dispensa gateway
- **[Alarme de fora de alcance](Alarme-de-fora-de-alcance)** — alerta por tempo sem sinal ou RSSI fraco, com agenda semanal
- **[Localização e mapa de trajeto](Localização-e-mapa-de-trajeto)** — marcadores `{lat}`/`{lon}`, modo trajeto por beacon, mapa
- **[Combinações de cliques](Combinações-de-cliques)** — reagir a sequências, não só a cliques isolados
- **[Alternativas sem auth key](Alternativas-sem-auth-key)** — VPN e IP local
- **[Perguntas frequentes](Perguntas-frequentes)**
- **[Limitações](Limitações)**

## Resumo

O comando emite anúncios Bluetooth em formato aberto (BTHome v2), com ou sem
encriptação AES-128-CCM. O telemóvel regista um scan que o próprio Android
mantém ativo mesmo com a app fechada, e que o acorda quando o comando emite.
Ao descodificar o clique, a app dispara um pedido HTTP para o endereço que
tiver configurado — ou, opcionalmente, verifica sequências de cliques
(combinações) e o alcance do próprio comando.

Não substitui um gateway fixo para sensores que ficam em casa — serve para
dispositivos BLU que andam consigo.
