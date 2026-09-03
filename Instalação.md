# Instalação

## Descarregar

Vá à [última Release](../../releases/latest) e descarregue o
`app-debug.apk`.

O APK é de depuração, assinado com a chave de debug — serve para uso pessoal,
não para a Play Store.

## Instalar

Abra o ficheiro descarregado. O Android vai pedir para autorizar a instalação
de fontes desconhecidas — aceite apenas para esta instalação, não é preciso
deixar a definição ativa.

## Antes de confiar nisto

Vá às definições de bateria do Android e ponha a app em **sem restrições**. A
Samsung e a Xiaomi matam processos em segundo plano de forma agressiva, e é
essa a causa mais comum de cliques perdidos.

## Configurar

1. Abrir a app e conceder as permissões pedidas (Bluetooth e, em versões mais
   antigas do Android, localização). Esta permissão de localização é exigida
   pelo próprio sistema para o scan Bluetooth funcionar — é diferente da
   permissão de localização pedida mais tarde, só se ativar
   [marcadores de localização ou o mapa de trajeto](Localização-e-mapa-de-trajeto).
2. **Detetar o comando** e carregar no botão durante a procura.
3. Escolher o comando na lista apresentada.
4. Preencher o endereço a chamar para os tipos de clique que interessam.
   Pode deixar em branco os que não usa.
5. **Começar a ouvir.**

## Marcadores disponíveis no endereço

| Marcador | Valor |
|---|---|
| `{evento}` | nome do clique (ex. "Clique duplo") |
| `{codigo}` | código numérico do evento |
| `{botao}` | índice do botão, para comandos com mais de um |
| `{mac}` | endereço do dispositivo |
| `{bateria}` | percentagem de bateria |
| `{rssi}` | força do sinal, em dBm |

Em POST, se não indicar corpo, é enviado automaticamente um JSON com todos
estes campos.

## Explorar a interface

Cada bloco da app (Escuta, Comandos, Configuração, Registo...) tem um "?"
junto ao título — toque para ver uma explicação curta do que aquele bloco
faz, sem sair do ecrã.

O botão 📑 no topo abre um ecrã com um interruptor por bloco, para
esconder os que não usa e manter o ecrã principal mais limpo.

## Testar antes de confiar

1. Com a app aberta, configure um endereço simples — por exemplo um tópico
   [ntfy.sh](https://ntfy.sh) — e carregue no comando. Deve aparecer
   `-> HTTP 200` no registo.
2. Bloqueie o telemóvel, espere alguns minutos, carregue novamente.
3. Repita ao fim de várias horas.
4. Repita fora de casa, com dados móveis em vez de wi-fi.

Só depois destes quatro passarem vale a pena confiar na app para algo real.
