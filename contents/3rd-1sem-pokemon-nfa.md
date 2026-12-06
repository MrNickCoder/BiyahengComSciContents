---
title: "Gotta Catch 'Em All in Automata: Modeling Pokémon Battles as an NFA"
slug: 3rd-1sem-pokemon-nfa
milestone: 3rd-year
date: 2025-11-15
summary: Translating classic turn-based Pokémon battle mechanics into a Non-deterministic Finite Automaton.
subjects:
  - AL102
tags:
  - Automata Theory
  - NFA
  - Formal Languages
coverImage: /images/pokemon-battle.jpg
---

![Pokemon Battle Screen](/images/pokemon-battle.jpg)

In **AL102 (Automata Theory and Formal Languages)**, one of the best ways to truly grasp state transitions and non-determinism is to model systems we already love. Instead of abstract $q_0$ and $q_1$ textbook examples, I modeled a classic turn-based **Pokémon battle loop** as a **Non-deterministic Finite Automaton (NFA)**.

### Why a Pokémon Battle is Non-Deterministic
In a Deterministic Finite Automaton (DFA), every input symbol from a given state leads to strictly one next state. In a Pokémon battle, however, identical player actions can branch into multiple possible outcomes depending on RNG (random number generation) and battle conditions:

* **Choosing `Run` from `Round Start`:** Depending on speed stats and escape odds, the `Run` input either loops back to `Round Start` (failed escape) or transitions into the accepting state `Escaped`.
* **Choosing `Select Move` from `Pokemon Fighting`:** A single move selection branches non-deterministically into three distinct states—`Hit`, `Crit`, or `Miss`.

### State Transition Diagram
Here is the complete NFA state diagram rendered, mapping every state, transition input, and accepting state (`Escaped` and `Enemy Faint`):

```mermaid
---
config:
    theme: default
    look: classic
    layout: dagre
---
stateDiagram-v2
    direction LR

    state "Round Start" as RoundStart
    state "Open Bag" as OpenBag
    state "Apply Buff" as ApplyBuff
    state "Pokemon Switch" as PokemonSwitch
    state "Pokemon Fighting" as PokemonFighting
    state "Enemy Faint" as EnemyFaint

    [*] --> RoundStart

    %% Bag Branch
    RoundStart --> OpenBag : Bag
    OpenBag --> ApplyBuff : Use Item
    ApplyBuff --> RoundStart : Next Round

    %% Switch Branch
    RoundStart --> PokemonSwitch : Switch
    PokemonSwitch --> RoundStart : Next Round

    %% Run Branch (Non-deterministic)
    RoundStart --> RoundStart : Run
    RoundStart --> Escaped : Run
    Escaped --> [*]

    %% Fight Branch (Non-deterministic)
    RoundStart --> PokemonFighting : Fight
    PokemonFighting --> Hit : Select Move
    PokemonFighting --> Crit : Select Move
    PokemonFighting --> Miss : Select Move

    %% Post-Move Outcomes
    Hit --> EnemyFaint : Damage
    Crit --> EnemyFaint : Damage
    Miss --> RoundStart : Next Round

    %% Enemy Faint Recovery
    EnemyFaint --> PokemonSwitch : Switch
    EnemyFaint --> [*]
```