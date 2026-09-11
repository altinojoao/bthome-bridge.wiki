# Perguntas frequentes

## O cenário de trajeto não dispara

**1. Verifique os logs de diagnóstico:** abra o ecrã de Diagnóstico do Trajeto e procure linhas `[D-cenarios]`. Indicam exatamente o que está a acontecer.

**2. Causas mais comuns:**

| Log | Causa | Solução |
|---|---|---|
| `historico=0pts` | Modo trajeto por beacon não está activo | Ative no cartão do comando |
| `inicioViagem=null` | Não foi detectada nenhuma viagem | Fazer o percurso; a app precisa de uma paragem inicial de 20+ min |
| `template=0pts` | Cenário sem percurso definido | Editar o cenário e guardar uma rota |
| `semelhanca=0%` | Percurso real não coincide com o template | Ver `dist_inicio` — se >5 km, o template está noutra zona |
| `dist_inicio=Xm` muito alto | Template definido noutra zona | Redefina o percurso centrado na zona real |

**3. Beacon não está em alcance** durante o percurso → adicione beacons adicionais ao cenário.

**4. Velocidade muito alta + percurso curto:** com 1 beacon a 90 km/h numa rota de 500 m, há ~4 pontos GPS. O algoritmo funciona com poucos pontos, mas adicionar um segundo beacon ajuda.

## O GPS está a drenar bateria

O GPS usa modo adaptativo desde a v1.0.65: activo a 1 s só quando o RSSI do beacon indica movimento, reduzido a 30 s quando parado, desligado após 5 min parado. Se continua a drenar, verifique se tem vários beacons com modo trajeto activo — cada beacon mantém o seu próprio detector de movimento.

## A app perde cliques com o ecrã apagado

Fabricantes com gestão agressiva de bateria (Samsung, Xiaomi, OnePlus) podem matar o scan BLE em segundo plano. Solução:

1. Definições → Bateria → A app → **Sem restrições**
2. Definições → Aplicações → A app → **Bateria → Sem restrições**
3. Em alguns Samsung: Definições → Cuidado do dispositivo → Bateria → **Desativar otimização** para a app

## O simulador não mostra a rota que guardei

Guarde de novo o cenário e verifique se o botão **Guardar** ficou activo (requer que a rota esteja selecionada). Se havia 1 única alternativa, é selecionada automaticamente; se havia várias, tem de tocar num botão de rota antes de guardar.

## A rota sempre calcula só 1 alternativa

O OSRM devolve alternativas quando há variantes significativas na rede viária. Se a rota directa é a única opção razoável, use **+ Via...** para adicionar um ponto de passagem intermédio (pino laranja) que força a rota a passar por lá, gerando uma variante diferente.

## Os pinos laranja desaparecem ao reabrir

Certifique-se de que toca num botão de rota antes de guardar. Os waypoints (pinos laranja) são guardados com a rota selecionada e restaurados ao reabrir para editar.

## Posso usar sem conta Shelly?

Sim. O campo de ação aceita qualquer URL — não é obrigatório usar a cloud Shelly. Ver [Alternativas sem auth key](Alternativas-sem-auth-key).

## A auth key da Shelly é segura?

A auth key dá controlo total da conta e não pode ser revogada individualmente. Não a partilhe nem exponha em capturas de ecrã. Envie-a sempre no **corpo** do pedido POST, nunca na URL (ficaria exposta em logs de proxy e histórico de rede).
