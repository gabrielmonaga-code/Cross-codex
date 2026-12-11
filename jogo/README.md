# CROSS: o jogo de tabuleiro

> Este é o **jogo de tabuleiro**. O **RPG de mesa** está em [rpg/](rpg/README.md).

Jogo cooperativo de **caçadores (agentes) contra monstros e heresias**, numa mansão ou tabuleiro de **salas**. O que está abaixo foi reconstruído a partir das cartas. Tudo marcado como `[inferido]` precisa de confirmação.

## Componentes conhecidos

| Componente | Arquivo |
|---|---|
| Cartas de **caçador** | [cacadores.md](cacadores.md) |
| Cartas de **monstro** (famílias × subtipos) | [monstros.md](monstros.md) |
| Cartas de **heresia** (chefes ou cultistas) | [heresias.md](heresias.md) |
| Cartas de **item** (um por subtipo de monstro) | [itens.md](itens.md) |
| Cartas de **comportamento** (a IA do monstro) | [comportamento.md](comportamento.md) |

## Mecânicas que aparecem nas cartas

- **Sanidade:** vários ataques "drenam pontos de sanidade do agente".
- **Medo / paralisia:** o agente perde um turno.
- **Intangibilidade:** um monstro "desvanece" e atravessa paredes para uma sala adjacente aleatória.
- **Tabuleiro de salas:** "move aleatoriamente no tabuleiro", "local adjacente", "remove um artefato da sala atual".
- **Veículo:** os caçadores **voltam ao veículo** para criar artefatos (Moizeis pula esse passo uma vez por jogo).
- **Artefatos / evidência:** existem na sala e o monstro pode destruí-los (o que sugere uma investigação para descobrir o tipo do monstro).
- **Dados:** 2d6 em várias habilidades.
- **Dano em quadrados:** Explosão estrelar ■■ e Buraco Negro ■■■ (dano em "blocos", não em número).

## Loop de jogo `[inferido]`

1. Os agentes exploram as salas e coletam **evidências** sobre a natureza do monstro, como em *Phasmophobia* ou *Betrayal*.
2. Identificam a **família e o subtipo**.
3. Voltam ao **veículo** para preparar o **item** certo.
4. Enfrentam o monstro, cuja ação a cada turno vem de uma **carta de comportamento**.

## Ficha dos stats

Cada monstro e heresia tem três números: **Ataque**, **Defesa** e **Movimento**. Os caçadores têm um número no topo e dois embaixo. `[aberto: o que significa cada um? Sugestão: topo = custo ou nível; embaixo à esquerda = vida; embaixo à direita = movimento]`

## Projetos irmãos no quadro de referências

O quadro geral também tem: **Rancho Boardgame**, um **one-shot RPG** (introdução, descobrimentos e fraquezas, ranchos, o grande sabotador, protagonistas) e o fluxograma de um sistema. `[aberto: fazem parte do universo CROSS?]`
