# Perguntas frequentes

### Preciso de estar perto de um gateway Shelly (dongle, Plus, Pro)?

Não. É esse o propósito do projeto — o telemóvel substitui o gateway. Nem em
casa, nem fora. O único requisito é o telemóvel estar perto do **comando**
(alcance Bluetooth normal, uns 10 m) e ter ligação à internet quando o
destino for a cloud.

### Preciso de estar na minha rede local (wi-fi de casa)?

Não, se o destino for a cloud Shelly (auth key) ou um serviço externo como o
ntfy. A rede local só entra em jogo se optar pela via da VPN — ver
[Alternativas sem auth key](Alternativas-sem-auth-key).

### Funciona com o telemóvel bloqueado?

Sim. O scan é registado no subsistema Bluetooth do Android via
`PendingIntent`, que continua ativo com a app fechada e o ecrã apagado. Ver
[Como funciona](Como-funciona).

### Porque é que o registo mostra o mesmo clique repetido vinte vezes?

Não mostra — a app filtra isso automaticamente. O comando *emite* o mesmo
pacote cerca de vinte vezes por clique, mas a app compara o ID de pacote e
ignora as repetições, contando-as à parte como "ecos".

### A auth key expira?

Não tem prazo de validade. Só muda se alterar a palavra-passe da conta
Shelly — nesse caso é preciso ir buscar a chave nova e atualizar o endereço
na app.

### Funciona no iPhone?

Não, e não há forma de o portar. O iOS não permite scan em segundo plano de
anúncios Bluetooth não conectáveis, em nenhum navegador ou app.

### A app está a consumir muita bateria, o que faço?

O modo de scan usado (`SCAN_MODE_LOW_LATENCY`) prioriza não perder cliques
sobre poupar bateria. Se o consumo for excessivo para o seu uso, é possível
mudar para um modo mais económico à custa de poder perder cliques rápidos —
consulte as notas técnicas no código-fonte.

### O comando está emparelhado com encriptação, o que acontece?

A app consegue decifrar as tramas (AES-128-CCM), mas precisa da chave de
32 caracteres hex introduzida manualmente no comando associado. Sem essa
chave, as tramas chegam ilegíveis e são descartadas — o registo não mostra
nada de útil sobre esses cliques.

A chave só é exposta pela Shelly através de ferramentas de debug BLE, não
pela app normal. Sem ela, é preciso desemparelhar o comando de outras apps
Shelly para voltar a anúncios abertos.

### Posso alertar quando um comando sai de alcance?

Sim, por comando: um alerta dispara se não chegar nenhum sinal (clique ou
anúncio) durante um tempo configurável, ou se o RSSI recebido for mais
fraco que um limite configurável. Requer que o comando tenha o modo
beacon ativado — sem beacon, o único sinal é o próprio clique, o que não
permite distinguir "fora de alcance" de "não foi premido".

O alerta pode ficar sempre ativo ou só dentro de uma agenda semanal
configurável por dia.

### É possível reagir a uma sequência de cliques, não só a um isolado?

Sim — um perfil pode ter o modo combinação ligado, que espera por uma
sequência específica (ex.: duplo → simples → longo) dentro de uma janela
de tempo configurável, em vez de reagir a cada clique isoladamente.

### Como sei que tipo de comando tenho?

O modelo aparece no ecrã principal depois de o detetar, junto com o
endereço. Um BLU Button 1 aparece como `SBBT-002C`.

### Posso ver onde estava quando cliquei no comando?

Sim — ative "Incluir localização" nesse comando e os cliques passam a
ficar marcados num mapa, com data, hora e um link para abrir a
localização numa app de mapas externa. Ver
[Localização e mapa de trajeto](Localização-e-mapa-de-trajeto).

### O mapa abre mas fica em branco, sem desenhar nada

O mapa usa OpenStreetMap, que precisa de rede para desenhar as
imagens do mapa-base — confirme que o telemóvel tem wi-fi ou dados
móveis ativos nesse momento. Os marcadores dos cliques já registados
continuam visíveis mesmo sem rede, só o fundo do mapa fica em branco.
