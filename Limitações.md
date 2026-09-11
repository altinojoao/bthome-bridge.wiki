# Limitações

## Gateway móvel, não fixo

A app funciona enquanto o telemóvel (e o beacon) estão em alcance um do outro (~100 m em campo aberto, menos com paredes). Para sensores fixos em casa, um gateway físico (Shelly Plus, dongle BLU) é mais adequado.

## Dependência de segundo plano do Android

O Android pode restringir scans BLE e pedidos GPS em segundo plano, especialmente em fabricantes com gestão agressiva de bateria (Samsung, Xiaomi, OnePlus). Sem a configuração "Sem restrições" na bateria, podem perder-se cliques e pontos GPS.

## Cenários de trajeto: requisitos de cobertura

Para detetar um percurso corretamente:

- O beacon tem de estar em alcance BLE durante **pelo menos parte** do percurso
- Com 1 beacon a 90 km/h num percurso de 500 m, há ~4 pontos GPS — funciona mas no limite. A partir de 2 beacons é mais robusto
- Percursos muito curtos (< 200 m) a alta velocidade (> 70 km/h) podem ter pontos GPS insuficientes
- Em zonas urbanas densas (GPS com multipath), o raio mínimo de 40 m pode ser insuficiente — aumente para 60–80 m

## Precisão GPS

- **Campo aberto:** 5–15 m típico após estabilização
- **Zona urbana (edifícios altos):** 15–80 m (multipath)
- **GPS "frio" (primeira leitura):** até 300 m — o GPS adaptativo por RSSI mantém o GPS aquecido em movimento para minimizar este efeito

## OSRM público

O cálculo de rotas usa o servidor público `router.project-osrm.org` — gratuito, sem chave, mas sujeito à política de uso do projeto (não usar excessivamente). Adequado para uso pontual ao criar cenários. Não há garantia de disponibilidade.

## Sem suporte a iOS

A API de scan BLE em segundo plano no iOS tem restrições que tornam esta abordagem inviável. A app é exclusivamente Android.

## Encriptação BTHome

Comandos com encriptação AES-128-CCM requerem que a chave esteja configurada na app. Sem a chave correta, os eventos são ignorados silenciosamente.
