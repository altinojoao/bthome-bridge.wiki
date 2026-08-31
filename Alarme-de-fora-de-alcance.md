# Alarme de fora de alcance

Por comando, é possível ativar um alerta que avisa quando o comando deixa
de estar "à mão" — útil para um botão que costuma andar consigo e cuja
ausência de sinal pode significar que ficou para trás.

## Como é detetado

O alarme dispara se se verificar **pelo menos uma** das duas condições:

- não chega **nenhum sinal** (clique ou anúncio) durante um tempo
  configurável — por omissão, 60 segundos
- o **último RSSI** recebido é mais fraco que um limite configurável —
  por omissão, -80 dBm

A verificação corre a cada 15 segundos em segundo plano.

## Requer modo beacon

Sem o modo beacon ativado no comando (na app Shelly), o único sinal que
ele emite é o clique em si — e um comando que simplesmente não foi
premido é indistinguível de um comando fora de alcance. Com o beacon
ativo, o comando emite anúncios periódicos mesmo sem interação, dando à
app algo para verificar continuamente.

## Agenda semanal

O alarme pode estar:

- **sempre ativo** (24 horas, todos os dias), ou
- **restrito a uma agenda semanal**, com um ou mais períodos por dia

Períodos que atravessam a meia-noite (ex.: 22:00–06:00) são suportados —
o alarme mantém-se ativo na madrugada do dia seguinte até ao fim desse
período, mesmo que esse dia não tenha nenhum período próprio definido.

Não é possível adicionar dois períodos que se sobreponham no mesmo dia
— a app rejeita a sobreposição e mantém o período já existente.

## O que acontece ao disparar

Um som de alarme toca (repetido a cada 60 segundos enquanto a condição
se mantiver) e o evento fica registado. O alarme desliga-se sozinho
assim que voltar a chegar sinal desse comando dentro do limite
configurado.
