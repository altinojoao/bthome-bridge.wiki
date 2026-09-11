# bthome-bridge / BluGateway

Telemóvel Android como gateway BLE para um comando Shelly BLU — sem a dongle USB, sem nenhum dispositivo Shelly por perto.

## Páginas

- **[Como funciona](Como-funciona)** — do clique ao pedido HTTP
- **[Instalação](Instalação)** — descarregar, instalar, configurar a bateria
- **[Ativar um cenário Shelly](Ativar-um-cenário-Shelly)** — endpoint `manual_run`, dispensa gateway
- **[Alarme de fora de alcance](Alarme-de-fora-de-alcance)** — alerta por tempo sem sinal ou RSSI fraco
- **[Localização e mapa de trajeto](Localização-e-mapa-de-trajeto)** — marcadores `{lat}`/`{lon}`, histórico no mapa
- **[Cenários de trajeto](Cenários-de-trajeto)** — detetar percursos e executar ações automaticamente
- **[Combinações de cliques](Combinações-de-cliques)** — reagir a sequências de cliques
- **[Alternativas sem auth key](Alternativas-sem-auth-key)** — VPN e IP local
- **[Perguntas frequentes](Perguntas-frequentes)**
- **[Limitações](Limitações)**

## Como funciona (resumo)

O comando emite anúncios Bluetooth (BTHome v2). O telemóvel mantém um scan activo mesmo com a app fechada e o ecrã apagado — o Android acorda a app quando o comando emite. A app descodifica o evento e dispara um pedido HTTP, executa combinações de cliques, verifica cenários de trajeto, ou regista a posição GPS.

Não substitui um gateway fixo para sensores que ficam em casa — serve para dispositivos BLU que andam consigo.
