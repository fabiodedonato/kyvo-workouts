# Kyvo — treinos na nuvem

Este repositório guarda os treinos do **Kyvo**, um app de HYROX para relógio Garmin (Forerunner 965).
O relógio baixa `workouts.txt` (pelo celular) toda vez que o Kyvo abre ou quando o atleta escolhe
"Atualizar da nuvem" no menu de treinos.

## Quando o atleta pedir um treino (texto, foto do quadro do box etc.)

1. Converta o treino para o formato abaixo e **acrescente uma linha** em `workouts.txt`
   (se já existir um treino com o mesmo nome, substitua a linha).
2. Faça **commit e push direto na `main`** — sem branch e sem pull request: o relógio só lê a `main`.
3. Responda com o nome do treino e a sequência, e lembre: no relógio, START → "Atualizar da nuvem"
   (o GitHub pode levar até 5 min para servir a versão nova).

Mantenha o arquivo curto (máx. 30 treinos): se passar disso, remova os mais antigos (os do fim da lista
são os mais novos). Não apague a linha de comentário do topo.

## Formato de `workouts.txt`

Uma linha por treino: `Nome|sequência`. Linhas começando com `#` são comentários.
Nome curto (até ~20 caracteres, aparece no menu do relógio), sem `|`.

Sequência: trechos separados por vírgula.

| Trecho | Significado |
|---|---|
| `R` | corrida |
| `SKI` `SPU` `SPL` `BBJ` `ROW` `FC` `SBL` `WB` | estações HYROX: SkiErg, Sled Push, Sled Pull, Burpee Broad Jump, Remo, Farmers Carry, Sandbag Lunges, Wall Balls |
| qualquer outro nome | exercício livre, ex. `THRUSTER`, `PULLDOWN`, `KB SWING`, `BOX JUMP` |
| `REST`, `DESCANSO` | descanso (não conta como estação) |

Meta opcional depois de `:` — `m`, `km`, `reps` (ou número puro), `min`, `s`:
`R:400m`, `R:1km`, `SKI:500m`, `WB:20 reps`, `FC:100m`, `R:5min`, `REST:60s`.

Repetição: `N x ( ... )`, ex. `4x(R:400m,WB:15 reps,REST:60s)`.

Regras importantes do relógio:
- Corrida ↔ estação é trocada **automaticamente** pelo detector de movimento.
- Trechos com meta de **tempo** (`min`/`s`) avançam sozinhos ao acabar (com bipe 3-2-1).
- Entre dois trechos do mesmo tipo seguidos (estação → estação, ou estação → descanso) não há como
  detectar a troca: dê **meta de tempo** a um deles (ex. `REST:30s`) ou o atleta aperta LAP.
- EMOM/AMRAP/For time sem corrida: use metas de tempo, ex. `10x(WB:20 reps,REST:40s)` ou `BURPEE:1min`.

## Exemplos

```
Simulado curto|R:500m,SKI:500m,R:500m,SPU:25m,R:500m,WB:50
Intervalado 5x|5x(R:3min,WB:15 reps,REST:60s)
Box quinta|2x(R:800m,PULLDOWN:15 reps,REST:30s,THRUSTER:12 reps,REST:30s,FC:60s,SBL:20 reps,REST:60s)
```
