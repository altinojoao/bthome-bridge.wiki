# Cenários de trajeto

Um cenário de trajeto deteta automaticamente quando percorreu um percurso específico e executa ações — notificações, chamadas HTTP, alertas Ntfy — sem qualquer interação manual.

**Exemplo:** "A chegar a Casa" — quando o telemóvel (e o beacon no bolso) percorre o trajeto habitual de regresso, a app deteta que está a 80 %+ de semelhança com o percurso guardado e dispara as ações configuradas.

## Criar um cenário

1. Abra **Cenários de trajeto** a partir do ecrã principal
2. Toque em **+ Novo cenário**
3. **Defina o percurso:** marque a origem (verde) e o destino (vermelho) no mapa — o OSRM calcula até 3 alternativas de rota
   - Se só aparecer 1 alternativa, toque em **+ Via...** e marque um ponto intermédio (laranja) para forçar uma variante diferente
   - Toque num pino laranja para o remover
4. Toque no botão da rota pretendida para a selecionar (se houver 1 única, é selecionada automaticamente)
5. Escolha o **beacon principal** (RadioButton) e opcionalmente **beacons adicionais** (Checkboxes)
6. Defina o **nome**, o **limiar** (% de semelhança para disparar, padrão 80 %) e o **raio** (metros de tolerância GPS, padrão 40 m)
7. Adicione as **ações** a executar
8. Toque em **Criar cenário**

## Editar um cenário

Ao abrir para editar, o mapa mostra o percurso guardado com os pinos de origem, destino e waypoints intermédios nos sítios exactos onde foram colocados. Para alterar o percurso, marque novos pontos — a rota recalcula automaticamente.

## Simular um cenário

Toque em **▶ Simular** num cenário existente para ver o algoritmo a "percorrer" o template ponto a ponto, em tempo real:

- **Linha azul tracejada:** percurso completo definido
- **Linha verde:** parte já "percorrida" pelo simulador
- **Marcador laranja:** ponto onde o limiar seria atingido e a ação dispararia
- **Painel inferior:** percentagem actual

Útil para confirmar se o percurso está bem definido antes de fazer o trajeto real.

## Como é detetado o percurso

A app usa um algoritmo **híbrido Map Matching + LCSS**:

**Map Matching** (principal): para cada ponto GPS real, projecta-o perpendicularmente no segmento mais próximo do percurso definido e mede a distância perpendicular. O progresso é medido em **metros**, não em número de pontos — proporcional independentemente da densidade do template ou do comprimento do percurso.

**LCSS** (complemento): usado quando o GPS tem poucas amostras (lacunas de sinal, percursos muito curtos). Garante que mesmo com 2–3 pontos GPS há deteção.

**Adaptações automáticas:**
- **Raio adaptativo:** o raio de tolerância escala com o espaçamento médio do template OSRM — percursos sinuosos com pontos a cada 8 m e percursos rectos com pontos a cada 50 m funcionam com o mesmo raio configurado
- **Entrada flexível:** o algoritmo começa no ponto do template mais próximo do primeiro ponto GPS real — funciona mesmo que o beacon só entre em alcance a meio do percurso
- **Janela adaptativa à velocidade:** escala com a distância média entre pontos GPS consecutivos — funciona a 10 km/h e a 90 km/h
- **Verificação de direção:** percursos no sentido inverso são rejeitados (semelhança ≤ 25 %)

## Diagnóstico

O ecrã **Diagnóstico do Trajeto** mostra logs `[D-cenarios]` com o detalhe de cada verificação: tamanho do histórico, início da viagem detectado, semelhança calculada vs limiar, e coordenadas dos primeiros pontos (para confirmar se o template e o GPS estão na mesma zona).

Quando um cenário dispara, aparece no **CartaoRegisto** (🚦 *Nome do cenário  XX%*) e no ecrã de Diagnóstico (✅ CENÁRIO DISPARADO).

## Requisitos

- O comando precisa de ter **Modo trajeto por beacon** activo
- O telemóvel precisa de permissão de **Localização em segundo plano**
- O beacon tem de estar em alcance Bluetooth durante o percurso

## Múltiplos beacons

Associe vários beacons a um cenário para aumentar a cobertura do percurso. Qualquer beacon da lista pode:
- Gravar pontos GPS para o histórico combinado
- Disparar a verificação de semelhança quando detetado
- Executar as ações quando o limiar é atingido

Os históricos de todos os beacons são agregados, ordenados por timestamp e deduplicados (pontos a menos de 2 s são eliminados).

## Notas técnicas

- **Intervalo GPS padrão:** 5 s (reduzível a 3 s para percursos muito curtos a alta velocidade)
- **Raio padrão:** 40 m (adequado a GPS urbano; aumentar para 60–100 m em zonas com muito multipath)
- **Limiar padrão:** 80 % (pode ser reduzido para 60–70 % se o percurso for muito curto ou o GPS muito ruidoso)
- **Beacon anúncia:** ~1 s (BLE)
- **Um cenário só dispara uma vez por viagem** — requer nova paragem de 20+ minutos para poder disparar de novo
