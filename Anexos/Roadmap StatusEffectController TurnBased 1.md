# Roadmap — Integração de StatusEffects no Combate em Turnos

  

## Visão Geral

Objetivo: reutilizar o sistema atual de StatusEffects, introduzindo um modelo híbrido de tempo (Realtime + Turn-Based), minimizando retrabalho e bugs.

  

Princípio:

> Um runtime de status, dois relógios.

  

---

  

## Fase 1 — Congelar Realtime durante Turn-Based

- Refatorar `StatusEffectController.Update()` → `AdvanceRealtime(float dt)`

- Bloquear execução quando estiver em combate por turnos

  

---

  

## Fase 2 — Expandir StatusEffectInstance

Adicionar suporte a turn-based:

- `RemainingTurns`

- `TurnsUntilNextTick`

- `IsTurnBased`

  

---

  

## Fase 3 — Enriquecer StatusEffect (Asset)

Adicionar:

- `secondsPerTurnEquivalent`

- `turnTickTrigger`

- `turnDurationTrigger`

  

---

  

## Fase 4 — API Turn-Based no Controller

Criar métodos:

- `EnterTurnBasedMode()`

- `ExitTurnBasedMode()`

- `ProcessTurnTick()`

- `ProcessTurnExpiration()`

  

---

  

## Fase 5 — Ajustar IBattler

Garantir acesso:

- `StatusEffectController`

  

---

  

## Fase 6 — Definir Gatilhos de Estado

Usar IBattleState:

- WaitForAction → valida restrições

- ApplyStatusEffects → ticks

- ResolveTurn → expiração

  

---

  

## Fase 7 — Integrar na State Machine

Fluxo:

1. WaitForAction → check stun

2. ExecutionAction → executar ação

3. ApplyStatusEffects → ticks

4. ResolveTurn → expiração

  

---

  

## Fase 8 — Melhorar TurnBaseCombatManager

Adicionar:

- `Update()`

- avanço de turno

- controle de índice e rodada

  

---

  

## Fase 9 — Conversão entre Modos

Ao entrar:

- converter segundos → turnos

  

Ao sair:

- converter turnos → segundos (se necessário)

  

---

  

## Fase 10 — Implementação Inicial

Prioridade:

- Stun

- Poison

- Regen

  

---

  

## Pontos Críticos

- Não duplicar instâncias de status

- Não misturar relógios simultaneamente

- Centralizar lógica no controller

  

---

  

## Conclusão

- Reaproveitamento máximo

- Baixo risco

- Alta flexibilidade para balanceamento
  
  
  
  
 ## V.2 
  
 # 🧠 Status Effect System — Real-Time ⇄ Turn-Based Conversion

## 🎯 Objetivo

Garantir que StatusEffects funcionem corretamente ao transitar entre:

- Combate em tempo real (overworld)
- Combate em turnos

O sistema deve:

- Evitar inconsistências de duração
- Preservar a intenção de design de cada efeito
- Permitir tradução semântica entre os modos
- Evitar congelamento indevido de efeitos

---

# 🧩 Problema Central

Nem todo StatusEffect:

- funciona igual em turnos
- ou sequer faz sentido em turnos

Exemplo:

- Poison → funciona normalmente
- Stun → precisa ser traduzido
- Slow (movimento) → não tem equivalente direto

---

# 🧠 Solução de Design

Substituir o antigo:

```csharp
bool usesTurnBasedDuration;
 
```
Por um modelo baseado em comportamento:
```csharp
TurnBasedTransitionMode turnBasedMode;
```

# 🧾 Enum de Comportamento

```csharp
public enum TurnBasedTransitionMode  
{  
    FullSimulation,     // converte e funciona normalmente em turnos  
    DurationOnly,       // não afeta o combate, mas consome duração  
    TranslatedEffect,   // possui comportamento especial no turn-based  
    Freeze,             // não consome duração nem afeta o combate  
    ExpireOnTransition  // removido ao entrar no combate em turnos  
}
```

# 📊 Classificação dos StatusEffects

## 1. FullSimulation

Efeitos que funcionam normalmente em turnos:

- Poison
    
- Burn
    
- Regen
    
- Buff/Debuff de ataque
    
- Buff/Debuff de defesa
    
- Resistências
    

✔ Converte duração  
✔ Converte tick  
✔ Afeta o combate

---

## 2. TranslatedEffect

Efeitos que precisam de interpretação diferente:

- Stun → perde turno
    
- Silence → bloqueia habilidades
    
- Root → impede ações específicas (se aplicável)
    

✔ Converte duração  
✔ Não usa tick padrão  
✔ Lógica executada pelo sistema de combate

---

## 3. DurationOnly

Efeitos sem impacto em turnos, mas com passagem de tempo:

- Slow (movimento)
    
- Buffs de mobilidade
    

✔ Converte duração  
❌ Não afeta combate  
✔ Continua “envelhecendo”

➡ Resolve o problema de sair da luta ainda com o mesmo efeito

---

## 4. Freeze

Efeitos pausados durante o combate:

✔ Não consome duração  
✔ Não afeta combate

⚠️ Usar com cautela

---

## 5. ExpireOnTransition

Efeitos removidos ao entrar no combate:

✔ Evita lixo de sistema  
✔ Usado para efeitos de overworld

---

# 🔁 Conversão de Tempo

## Fórmula base

remainingTurns = ceil(remainingTime / secondsPerTurn)

## Tick Interval

turnTickInterval = ceil(tickIntervalSeconds / secondsPerTurn)

## Regra especial

Se:

tickIntervalSeconds == 0

Então:

turnTickInterval = 1

➡ Tick ocorre todo turno

---

# 🔧 ConvertActiveEffectsToTurnBased()

## Responsabilidade

- Converter todos os efeitos ativos para o contexto de turnos
    
- Aplicar política baseada no `turnBasedMode`
    
- Preparar instâncias para o TurnBasedCombatManager
    

---

## Fluxo
```csharp
foreach (var inst in activeEffects)  
{  
    var effect = inst.effectData;  
  
    switch (effect.turnBasedMode)  
    {  
        case FullSimulation:  
            ConvertDuration(inst);  
            ConvertTick(inst);  
            break;  
  
        case DurationOnly:  
            ConvertDuration(inst);  
            DisableTick(inst);  
            break;  
  
        case TranslatedEffect:  
            ConvertDuration(inst);  
            MarkAsTranslated(inst);  
            break;  
  
        case Freeze:  
            MarkAsFrozen(inst);  
            break;  
  
        case ExpireOnTransition:  
            MarkForRemoval(inst);  
            break;  
    }  
  
    inst.isTurnBased = true;  
}

```

---

# 🔄 Comportamento Durante o Combate

## FullSimulation

- Tick baseado em turnos
    
- Aplica efeito normalmente
    

## DurationOnly

- Reduz duração a cada turno
    
- Não executa lógica de efeito
    

## TranslatedEffect

- Não usa tick automático
    
- CombatManager decide efeito
    

Exemplo:

- Stun → skip turno
    

## Freeze

- Não reduz duração
    
- Não executa lógica
    

---

# 🔙 Conversão de Volta (Turn-Based → Real-Time)

## Objetivo

Restaurar coerência ao sair do combate

---

## Regras

### FullSimulation / DurationOnly / TranslatedEffect

remainingTime = remainingTurns * secondsPerTurn

---

### Freeze

- Mantém tempo original intacto
    

---

### ExpireOnTransition

- Já removido
    

---

# ⚠️ Decisão Importante

## NÃO congelar efeitos por padrão

Problema:

> Jogador entra com Slow → luta → sai ainda lento

Solução adotada:

✔ Default = DurationOnly

➡ Tempo passa mesmo sem efeito ativo

---

# 🧠 Princípio de Design

> Ignorar efeito ≠ congelar tempo

---

# 📦 Estrutura Final do StatusEffect
```csharp
public class StatusEffectData  
{  
    public float durationSeconds;  
    public float tickIntervalSeconds;  
  
    public int expectedLifetimeInTurns;  
    public int turnTickInterval;  
  
    public TurnBasedTransitionMode turnBasedMode;  
}
```


---

# 📦 Estrutura do StatusEffectInstance

```csharp
public class StatusEffectInstance  
{  
    public float remainingTime;  
    public int remainingTurns;  
  
    public bool isTurnBased;  
    public bool isFrozen;  
    public bool isTranslated;  
}
```



---

# 🚧 Próximos Passos

## Fase 1 — Modelagem

-  Remover `usesTurnBasedDuration`
    
-  Adicionar `TurnBasedTransitionMode`
    
-  Atualizar assets existentes
    

---

## Fase 2 — Conversão

-  Implementar `ConvertActiveEffectsToTurnBased()`
    
-  Implementar conversão reversa
    

---

## Fase 3 — Integração com combate

-  Adaptar TurnBasedCombatManager
    
-  Implementar lógica de TranslatedEffect
    
-  Garantir consumo de duração por turno
    

---

## Fase 4 — Polimento

-  Testar edge cases (entrada/saída rápida de combate)
    
-  Ajustar balanceamento de duração
    
-  Validar UX (sensação do jogador)
    

---

# 🧠 Regra de Ouro

> Todo StatusEffect deve declarar explicitamente seu comportamento em turn-based.