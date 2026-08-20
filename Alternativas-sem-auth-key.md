# Alternativas sem auth key

Se não quiser guardar a auth key no telemóvel, a cloud Shelly deixa de estar
disponível como destino — é o único mecanismo de autenticação que a API
oferece. Restam três caminhos.

## VPN até casa + IP local

Se o seu router suportar WireGuard nativamente, é a solução mais limpa: sem
chave, sem cloud, nada sai de casa.

O telemóvel liga-se à VPN e a app chama o dispositivo diretamente:

```
http://192.168.1.50/rpc/Switch.Toggle?id=0
```

**O que se perde:** os cenários vivem na cloud, não no dispositivo. Por esta
via aciona-se um dispositivo individual, não um cenário. Se o cenário for
simples (um ou dois dispositivos), replicar a lógica na app costuma bastar.

**O que é preciso:** um servidor VPN em casa — no router, se suportar, ou
numa máquina sempre ligada (Raspberry Pi, por exemplo).

## Intermediário próprio

Um webhook seu — Home Assistant exposto, um script num VPS, uma função em
nuvem — recebe o pedido da app e é ele que guarda a auth key e fala com a
Shelly. A chave sai do telemóvel, mas continua a existir, agora nesse
intermediário.

Só compensa se esse intermediário já existir por outra razão, ou se
gerir várias automações que beneficiem de um ponto central.

## Script num dispositivo Shelly próprio

Um Shelly Plus/Pro corre scripts mJS e consegue fazer pedidos HTTP curtos na
rede local. Pode fazer *polling* a um serviço de mensagens (como o
[ntfy.sh](https://ntfy.sh)) de X em X segundos, e ao ver uma mensagem nova,
chamar os outros dispositivos Shelly por IP.

**Limitações a conhecer:**

- O mJS do Shelly **não tem cliente WebSocket de saída** — só pedidos HTTP
  curtos, pedido e resposta. Streams ou ligações persistentes não são opção.
- O polling introduz latência: com um intervalo de 5-10 segundos, é o tempo
  máximo até o clique ter efeito.
- Se usar um tópico público num serviço como o ntfy, **qualquer pessoa que
  souber o nome do tópico pode publicar lá** e disparar as suas automações.
  Use um nome longo e aleatório, nunca partilhado, ou acrescente um segredo
  verificável na mensagem.
- Esta via dispensa a auth key da Shelly, mas ainda assim não aciona
  *cenários* — só dispositivos individuais por IP, tal como a VPN.

## Resumo

| Via | VPN? | auth key? | Cenários? | Latência |
|---|---|---|---|---|
| auth key na app | não | sim | sim | imediata |
| VPN + IP local | sim | não | não | imediata |
| Intermediário próprio | não | sim (lá) | sim | imediata |
| Script + polling num Shelly | não | não | não | alguns segundos |

Não há caminho que dispense simultaneamente a chave **e** mantenha o acesso a
cenários da cloud — a Shelly não oferece outro mecanismo de autenticação para
o `manual_run`.
