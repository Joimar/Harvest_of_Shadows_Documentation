# Harvest of Shadows
## Immunity System — Design Log

**Versão:** 0.56  
**Última atualização:** 14/12/2026  
**Estado:** Design conceitual consolidado — implementação pendente  
**Projeto:** Harvest of Shadows  
**Engine:** Unity 2022.3 / C#

---

# 1. Objetivo do sistema

Implementar um sistema de imunidades capaz de impedir a aplicação ou a continuidade de determinadas fontes de efeitos sobre personagens.

O sistema deve funcionar com:

- StatusEffects.
- Passivas de equipamentos.
- Passivas de personagens e inimigos.
- Modificadores concedidos por auras.
- Imunidades temporárias e permanentes.
- Múltiplas fontes concedendo a mesma imunidade.

O objetivo não é criar imunidades específicas para todas as operações matemáticas do jogo, mas oferecer **uma classificação semântica de fontes**, utilizada para produzir interações estratégicas.

As imunidades devem ser previsíveis, independentes da ordem de execução dos componentes Unity e suficientemente simples para permitir expansão futura.

---

# 2. Princípios fundamentais

## IM-001 — Classificação declarativa

**Estado: CONFIRMADO**

As imunidades são determinadas exclusivamente pelas `ImmunityTags` declaradas nas fontes.

O sistema não deve inferir classificações a partir de:

- Tipos de CombatMod.
- Operações flat ou multiplicativas.
- Valores positivos ou negativos.
- `EffectRoute`.
- `StatusFamily`.
- `StatusEffectsTags`.
- Resultados matemáticos produzidos por modificadores.

Exemplo:

Um StatusEffect classificado como `Haste`, que também concede +20% de MaxHP, não deve ser bloqueado por uma imunidade a `MaxHPIncrease` se não possuir essa classificação.

O comportamento é intencional.

**O designer é a autoridade sobre a classificação de uma fonte.**

## IM-002 — Correspondência de tags

**Estado: CONFIRMADO**

Uma fonte convencional é incompatível com um receptor quando existe pelo menos uma correspondência entre:

1. As `ImmunityTags` declaradas na fonte.
2. As imunidades efetivamente concedidas ao receptor.

Conceitualmente:

```csharp
bool isImmune =
    (target.ActiveImmunities & source.ImmunityTags) != 0;
```

O código acima é ilustrativo e não determina a representação final das coleções.

Não existe prioridade ou hierarquia entre tags.

Uma única correspondência é suficiente.

## IM-003 — Atomicidade da supressão

**Estado: CONFIRMADO**

A unidade de avaliação de imunidade é a fonte inteira.

Isso significa:

- Um StatusEffect é aceito ou rejeitado integralmente.
- Uma passiva é ativada ou suprimida integralmente.
- CombatMods individuais não são filtrados diretamente pelo resolvedor.

Exemplo:

**Bênção da Piedade**

Efeitos:

- +20% de cura recebida.
- −10% de ataque.

Classificação:

`HealingAmplification`

Um inimigo imune a `HealingAmplification` rejeita o pacote inteiro.

Um inimigo imune apenas a `HealingReduction` aceita ambos os efeitos.

Não existe supressão parcial de CombatMods dentro da mesma fonte.

## IM-004 — Independência das classificações

**Estado: CONFIRMADO**

`ImmunityTags`, `StatusFamily` e `StatusEffectsTags` são sistemas conceitualmente independentes.

Uma fonte pode pertencer à família `Poison` sem necessariamente possuir a classificação de imunidade `Poison`.

Essa independência permite construir efeitos especiais que preservam a identidade de uma família, mas possuem regras diferentes de imunidade.

Não há herança automática entre as classificações.

## IM-005 — Fontes sem ImmunityTags

**Estado: CONFIRMADO**

Uma fonte sem `ImmunityTags` é válida.

Ela não pode ser bloqueada por correspondência de imunidades.

A ausência de classificação não significa necessariamente um erro de autoria.

---

# 3. Taxonomia de imunidades

## IM-006 — Categorias relacionadas a condições

**Estado: TAXONOMIA INICIAL DEFINIDA, SUJEITA A REVISÕES PONTUAIS**

Categorias candidatas:

| ImmunityTag | Responsabilidade |
|---|---|
| `Poison` | Fontes classificadas como venenosas |
| `Burn` | Fontes classificadas como queimadura |
| `Bleed` | Fontes classificadas como sangramento |
| `Regen` | Fontes classificadas como regeneração |
| `InsanityGain` | Fontes classificadas como aumento de insanidade |
| `InsanityRecovery` | Fontes classificadas como recuperação de insanidade |
| `Haste` | Fontes classificadas como aceleração |
| `Slow` | Fontes classificadas como lentidão |
| `Stun` | Fontes classificadas como atordoamento |
| `Confusion` | Fontes classificadas como confusão |

Observações:

- `Stun` e `Confusion` são independentes.
- Não existe categoria genérica `CrowdControl` nesta versão.
- `Regen` permanece sujeito às conclusões da discussão específica sobre regeneração.
- Não há exigência de correspondência automática com `StatusFamily`.

## IM-007 — Categorias relacionadas a modificadores estatísticos

**Estado: CONFIRMADO CONCEITUALMENTE**

A taxonomia foi revisada para distinguir fontes amplificadoras de fontes redutoras.

| ImmunityTag | Responsabilidade |
|---|---|
| `MaxHPIncrease` | Fontes classificadas como aumento de HP máximo |
| `MaxHPReduction` | Fontes classificadas como redução de HP máximo |
| `MaxInsanityIncrease` | Fontes classificadas como aumento da insanidade máxima |
| `MaxInsanityReduction` | Fontes classificadas como redução da insanidade máxima |
| `HealingAmplification` | Fontes classificadas como amplificação da eficácia de cura |
| `HealingReduction` | Fontes classificadas como redução da eficácia de cura |
| `MovementSpeedIncrease` | Fontes classificadas como aumento de velocidade de movimento |
| `MovementSpeedReduction` | Fontes classificadas como redução de velocidade de movimento |

**Total inicial: 18 categorias candidatas**, incluindo as dez relacionadas a condições.

A classificação não depende de operações matemáticas específicas.

Um modificador flat e um modificador multiplicativo podem pertencer à mesma categoria semântica.

### Histórico da decisão

As seguintes categorias genéricas foram abandonadas:

| Categoria removida | Substituição |
|---|---|
| `MaxHPAlteration` | `MaxHPIncrease` + `MaxHPReduction` |
| `MaxInsanityAlteration` | `MaxInsanityIncrease` + `MaxInsanityReduction` |
| `HealingModifiers` | `HealingAmplification` + `HealingReduction` |
| `MovementSpeedModifiers` | `MovementSpeedIncrease` + `MovementSpeedReduction` |

**Justificativa:**

A separação aumenta a legibilidade das imunidades e oferece maior controle ao designer.

Para criar uma criatura imune tanto a bônus quanto a penalidades de cura, basta conceder ambas as imunidades.

Não é necessário introduzir tags genéricas ou hierarquia de classificações.

## IM-008 — Escopo de MaxInsanity

**Estado: CONFIRMADO CONCEITUALMENTE**

As categorias `MaxInsanityIncrease` e `MaxInsanityReduction` dizem respeito à alteração da insanidade máxima.

Elas não são equivalentes a `InsanityGain` e `InsanityRecovery`, que se referem a efeitos sobre a insanidade atual.

Essa distinção deve permanecer explícita.

## IM-009 — Categorias não implementadas

**Estado: DECISÃO DE ESCOPO**

Não é necessário criar uma ImmunityTag para cada tipo de CombatMod.

Modificadores de dano causado, chance crítica, esquiva, velocidade de ataque, redução de cooldown e outros atributos não precisam receber categorias próprias inicialmente.

Novas categorias devem surgir de necessidades concretas de gameplay.

Imunidades e resistências elementais ao dano pertencem preferencialmente ao sistema de mitigação, como `DefensiveProfile`, e não à taxonomia de `ImmunityTags`.

---

# 4. Imunidades como fontes atômicas

## IM-010 — Separação entre fontes convencionais e fontes imunizantes

**Estado: CONFIRMADO**

O sistema distingue dois tipos de fonte.

### Fontes convencionais

Podem:

- Possuir `ImmunityTags`.
- Conter CombatMods.
- Executar AutoCast.
- Produzir efeitos convencionais.
- Ser suprimidas ou removidas por imunidade.

Não podem conceder imunidades diretamente.

### Fontes imunizantes

Podem:

- Conceder uma ou várias imunidades.

Não podem:

- Possuir `ImmunityTags` de suscetibilidade.
- Conter CombatMods adicionais.
- Executar outros efeitos de gameplay na mesma definição.

**Uma fonte imunizante possui a responsabilidade exclusiva de conceder imunidades.**

Essa restrição é denominada **atomicidade das fontes imunizantes**.

## IM-011 — Múltiplas imunidades por fonte

**Estado: CONFIRMADO**

Uma fonte imunizante pode conceder várias imunidades.

Exemplo:

**Proteção Absoluta**

Concede:

- `Poison`
- `Bleed`
- `Stun`

A configuração é válida porque todos os efeitos da fonte são concessões de imunidade.

## IM-012 — Imunidades não suprimem imunidades

**Estado: CONFIRMADO**

Uma fonte imunizante não possui `ImmunityTags` de suscetibilidade.

Consequentemente, nenhuma imunidade poderá suprimi-la por correspondência de tags.

Fontes imunizantes coexistem sem disputar precedência.

Essa propriedade elimina os conflitos circulares diretos entre imunidades.

## IM-013 — Imunidade não significa irremovibilidade absoluta

**Estado: DISTINÇÃO CONCEITUAL**

A atomicidade impede que uma fonte imunizante seja removida por correspondência de `ImmunityTags`.

Isso não impede que ela deixe de existir por seu ciclo de vida normal.

Exemplos:

- Expiração de um StatusEffect.
- Remoção de um equipamento que concede uma passiva imunizante.
- Desaparecimento da fonte.

Outras formas de remoção, como Dispel, dependem das regras próprias desses sistemas e não foram redefinidas neste design.

---

# 5. Agregação das imunidades

## IM-014 — Imunidades pertencem às fontes

**Estado: CONFIRMADO**

As imunidades efetivas de um personagem são determinadas pelas fontes imunizantes que permanecem ativas.

Uma imunidade intrínseca, caso exista, também deverá ser representada por uma fonte reconhecida pelo sistema.

## IM-015 — Agregação por existência

**Estado: CONFIRMADO**

Um receptor é considerado imune a uma tag quando pelo menos uma fonte ativa concede essa imunidade.

Múltiplas fontes com a mesma imunidade não aumentam sua eficácia.

Exemplo:

| Fonte | Imunidade concedida |
|---|---|
| Anel de Purificação | `Poison` |
| Bênção Divina | `Poison` |
| Armadura Encantada | `Bleed` |

Imunidades efetivas:

`Poison | Bleed`

Se o anel for removido, a imunidade a `Poison` permanece enquanto a Bênção Divina continuar ativa.

## IM-016 — Ordem de entrada irrelevante para a agregação

**Estado: CONFIRMADO**

A ordem de entrada das fontes imunizantes não altera o conjunto efetivo de imunidades.

Não existe prioridade cronológica entre fontes imunizantes.

O conjunto efetivo corresponde à união das imunidades concedidas pelas fontes válidas.

---

# 6. Ciclo de vida dos StatusEffects

## IM-017 — Bloqueio na aplicação

**Estado: CONFIRMADO**

Quando um StatusEffect tenta ser aplicado a um receptor, suas `ImmunityTags` são comparadas às imunidades efetivas do alvo.

Se houver correspondência, a aplicação é rejeitada.

O efeito não é aplicado parcialmente.

## IM-018 — Remoção de StatusEffects existentes

**Estado: CONFIRMADO**

Quando uma nova imunidade é adquirida, os StatusEffects já ativos e incompatíveis são removidos.

A remoção deve interromper:

- Processamento periódico.
- Contribuições de CombatMods.
- Demais comportamentos vinculados à instância removida.

## IM-019 — Ausência de restauração automática

**Estado: CONFIRMADO**

StatusEffects removidos por imunidade não são restaurados quando a imunidade termina.

Não existe fila de efeitos bloqueados aguardando aplicação posterior.

Uma nova aplicação poderá ocorrer normalmente após o término da imunidade.

## IM-020 — Aplicação individual por receptor

**Estado: CONFIRMADO**

A imunidade é avaliada individualmente para cada receptor elegível.

Uma magia em área pode atingir vários personagens, mas somente os receptores imunizados rejeitam o StatusEffect incompatível.

O bloqueio não cancela automaticamente a magia inteira.

## IM-021 — Feedback de imunidade

**Estado: REQUISITO DE DESIGN**

Uma aplicação rejeitada por imunidade deve produzir feedback compreensível, como `IMMUNE`.

O feedback deve corresponder a uma tentativa real de aplicação.

Alvos que não eram elegíveis para receber o efeito não devem produzir feedback de imunidade.

---

# 7. Ciclo de vida das passivas

## IM-022 — Supressão em vez de remoção

**Estado: CONFIRMADO**

Uma passiva incompatível com as imunidades de seu receptor não é destruída.

Ela permanece associada à sua fonte, mas suas contribuições ficam suprimidas.

Quando a incompatibilidade desaparece, a passiva pode voltar a funcionar.

## IM-023 — Equipamentos permanecem equipados

**Estado: CONFIRMADO**

As imunidades não impedem que um item seja equipado.

Estar equipado não significa necessariamente produzir todos os seus efeitos.

O equipamento continua ocupando seu slot normalmente, mesmo quando uma de suas passivas está suprimida.

## IM-024 — Supressão individual por PassiveSO

**Estado: CONFIRMADO**

Um equipamento pode possuir várias passivas independentes.

A supressão de uma passiva não afeta automaticamente as demais.

Exemplo:

**Armadura Invencível do Sangue**

Passivas:

1. AutoCast que aplica `Poison`.
2. Bônus elevado de defesa.

Se a primeira passiva for suprimida, a segunda continua funcionando.

Da mesma forma, se apenas o StatusEffect `Poison` produzido pelo AutoCast for removido, isso não significa que a passiva emissora ou o bônus de defesa devam ser removidos.

## IM-025 — Remoção do equipamento

**Estado: CONFIRMADO**

Se um equipamento for removido enquanto suas passivas estiverem suprimidas, suas instâncias deixam de existir.

A perda posterior da imunidade não recria passivas de itens que não estão mais equipados.

## IM-026 — Reconciliação das fontes

**Estado: CONFIRMADO CONCEITUALMENTE**

O conjunto de passivas efetivamente ativas deve ser recalculado quando ocorrer uma alteração relevante nas fontes ou nas imunidades.

Também deve ser reconstruído quando o personagem for carregado.

O resultado não pode depender da ordem incidental de execução de `Awake`, `Start` ou outros métodos do Unity.

O estado de supressão é derivado das fontes existentes.

---

# 8. Auras e AutoCast

## IM-027 — A passiva não herda tags dos efeitos produzidos

**Estado: CONFIRMADO**

Uma passiva `AutoCast` não herda automaticamente as `ImmunityTags` dos StatusEffects que sua magia produz.

Exemplo:

Uma passiva executa periodicamente uma magia em área que aplica `Poison` aos inimigos.

Isso não obriga a passiva a possuir `ImmunityTags.Poison`.

A classificação da passiva é independente da classificação do StatusEffect.

## IM-028 — Separação das responsabilidades

**Estado: CONFIRMADO**

A execução de um AutoCast envolve responsabilidades distintas:

| Sistema | Responsabilidade |
|---|---|
| AutoCast | Determina quando tentar executar a magia |
| Spell | Determina os alvos e os efeitos produzidos |
| StatusEffect | Determina sua classificação e interação com imunidades |

Uma imunidade ao StatusEffect não impede automaticamente a execução do AutoCast.

## IM-029 — Elegibilidade de alvo não é imunidade

**Estado: CONFIRMADO**

Antes de avaliar a imunidade, a magia deve determinar quais personagens são elegíveis para receber seus efeitos.

A seleção pode depender de:

- Layers.
- Alcance.
- Alinhamento.
- Regras próprias de targeting.

Exemplo:

Uma magia em área afeta exclusivamente `Enemies`.

O jogador não precisa de imunidade a `Poison` para evitar o veneno produzido por essa magia, pois não é um alvo elegível.

## IM-030 — Imunidade não cancela o emissor

**Estado: CONFIRMADO**

Um AutoCast pode continuar funcionando enquanto seu proprietário possui imunidade ao StatusEffect que a magia produz.

O StatusEffect será rejeitado apenas quando sua aplicação encontrar um receptor imunizado.

Se a própria passiva emissora possuir uma `ImmunityTag` incompatível com as imunidades do proprietário, ela poderá ser suprimida.

## IM-031 — Auras com múltiplos receptores

**Estado: DIRETRIZ ARQUITETURAL DEFINIDA**

Uma aura deve considerar a elegibilidade e as imunidades de cada receptor individualmente.

A imunidade de um receptor não deve desativar a aura inteira para os demais.

No modo Real-Time, isso precisa ser respeitado na contribuição dos modificadores aos receptores.

No modo Turn-Based, a avaliação deve preservar a origem das contribuições registradas no contexto de combate.

Os detalhes de integração pertencem à implementação futura.

---

# 9. AutoCast — Temporização

## RT-001 — Reset do temporizador

**Estado: CONFIRMADO**

Quando uma passiva AutoCast é ativada, seu temporizador inicia um novo ciclo.

Quando a passiva é desativada, interrompe seu funcionamento.

Ao retornar, reinicia seu intervalo.

Não é necessário preservar o tempo restante anterior.

## RT-002 — Delay inicial

**Estado: IMPLEMENTADO — CONFORME CONFIRMAÇÃO DO DESENVOLVEDOR**

O primeiro AutoCast deve aguardar o intervalo completo configurado.

Exemplo:

`AutoCastInterval = 10 segundos`

| Tempo | Comportamento |
|---|---|
| 0s | Passiva ativada |
| 5s | Nenhuma execução |
| 10s | Primeira tentativa |
| 20s | Segunda tentativa |

A primeira tentativa não deve ocorrer imediatamente após a ativação.

## RT-003 — Reequipamento reinicia o ciclo

**Estado: CONFIRMADO**

Desequipar e reequipar um item reinicia o temporizador da passiva.

Isso é intencional.

O jogador perde o progresso do intervalo anterior.

Essa característica também impede que o reequipamento seja utilizado para antecipar a primeira tentativa de AutoCast.

## RT-004 — Reconstrução de estado

**Estado: CONFIRMADO**

Ao reconstruir passivas durante o carregamento do personagem, o AutoCast inicia um novo ciclo.

Não é necessário persistir os temporizadores transitórios das passivas.

## RT-005 — Cooldown das magias

**Estado: FORA DO ESCOPO DA CORREÇÃO**

Foi observado que o AutoCast utiliza diferentes caminhos de execução conforme o targeting.

A uniformização do cooldown entre esses caminhos foi considerada, mas não foi aprovada como requisito da correção do delay inicial.

A decisão final foi preservar o funcionamento atual das magias e corrigir apenas a temporização do AutoCast.

## RT-006 — Supressão interrompe execução

**Estado: REQUISITO PARA A FUTURA IMPLEMENTAÇÃO**

Quando uma passiva for suprimida por imunidade, ela não poderá continuar executando seus comportamentos periódicos.

Isso inclui AutoCast e processamento de auras pertencentes à passiva suprimida.

A futura implementação precisará assegurar que `PassiveInstance.Tick()` respeite o estado efetivo da passiva.

---

# 10. Validação estrutural

## VAL-001 — Atomicidade obrigatória

**Estado: REQUISITO CONFIRMADO**

Uma fonte imunizante não pode:

- Possuir `ImmunityTags` de suscetibilidade.
- Conter CombatMods adicionais.
- Combinar concessão de imunidade com outros comportamentos de gameplay.

Essa verificação deve ser aplicada às definições de `StatusEffect` e `PassiveSO`.

O objetivo é impedir configurações que violem a separação entre fontes imunizantes e convencionais.

## VAL-002 — Autossupressão

**Estado: RESOLVIDO PELA ATOMICIDADE**

Uma fonte não pode conceder uma imunidade e simultaneamente ser suscetível a essa mesma imunidade.

A regra geral de atomicidade é mais restritiva: fontes imunizantes não possuem qualquer `ImmunityTag` de suscetibilidade.

Portanto, a autossupressão direta deixa de ser uma configuração válida.

## TD-001 — Validação semântica de CombatMods

**Estado: DÍVIDA TÉCNICA — PRIORIDADE BAIXA**

Futuramente, o Unity Editor poderá verificar se as classificações declaradas parecem coerentes com os CombatMods de uma fonte.

Exemplo:

Uma fonte classificada como `HealingReduction`, mas que aparentemente apenas aumenta a eficácia de cura.

Esse tipo de inconsistência poderá produzir avisos.

Entretanto:

- O validador não deve corrigir automaticamente as tags.
- Os avisos não devem impedir combinações legítimas.
- O resolvedor runtime continuará respeitando exclusivamente a classificação declarada.

Essa validação não é requisito para a implementação inicial.

## TD-002 — Dependências indiretas de AutoCast

**Estado: DOCUMENTADO — SEM NECESSIDADE DE NOVA REGRA INICIAL**

É tecnicamente possível que uma passiva AutoCast produza um StatusEffect imunizante que, por sua vez, suprima a própria passiva emissora.

Isso pode criar um ciclo temporal:

1. AutoCast aplica imunidade.
2. A imunidade suprime o AutoCast.
3. O StatusEffect imunizante expira.
4. A passiva volta a funcionar.
5. O ciclo pode recomeçar.

Essa situação não representa necessariamente uma oscilação infinita no mesmo frame.

Trata-se de uma interação temporal entre fontes com ciclos de vida distintos.

Não foi aprovada uma regra adicional para proibir automaticamente essa configuração.

A análise das dependências indiretas poderá ser aprimorada futuramente.

---

# 11. Decisões arquiteturais descartadas

Esta seção registra propostas discutidas, mas que **não devem ser utilizadas como referência para a implementação atual**.

## HIST-001 — Imunidades simétricas obrigatórias

**Estado: DESCARTADO**

Inicialmente foram propostas categorias genéricas que bloqueavam simultaneamente fontes amplificadoras e redutoras de um atributo.

Exemplo:

`HealingModifiers`

A proposta foi abandonada em favor de categorias específicas:

`HealingAmplification` e `HealingReduction`.

Imunidades simétricas continuam possíveis por composição das duas imunidades.

## HIST-002 — Prioridade FIFO

**Estado: DESCARTADO**

Foi considerada uma política em que a primeira fonte imunizante teria precedência sobre fontes posteriores.

A política não será necessária porque fontes imunizantes atômicas não podem suprimir umas às outras.

## HIST-003 — Prioridade LIFO

**Estado: DESCARTADO**

Também foi considerada uma política em que fontes mais recentes poderiam prevalecer sobre fontes anteriores.

Foi abandonada pelo mesmo motivo.

## HIST-004 — Índices de entrada

**Estado: DESCARTADO PARA RESOLUÇÃO DE IMUNIDADES**

Foi proposta a atribuição de índices incrementais às fontes para garantir uma ordem determinística de resolução.

Essa proposta resolveria alguns conflitos de precedência, mas exigiria regras adicionais para dependências circulares.

Com a adoção de fontes imunizantes atômicas, índices de entrada deixaram de ser necessários para resolver conflitos entre imunidades.

Isso não impede que outros sistemas utilizem índices cronológicos para finalidades independentes.

## HIST-005 — Resolvedor de dependências circulares

**Estado: DESNECESSÁRIO PARA O ESCOPO ATUAL**

Foram investigados modelos envolvendo:

- Dependências entre efeitos.
- Ciclos de supressão.
- Precedência temporal.
- Resolução determinística de fontes.

A decisão final foi restringir estruturalmente as fontes imunizantes, eliminando a necessidade de um resolvedor especializado para conflitos diretos entre imunidades.

## HIST-006 — Refatoração ampla dos cooldowns

**Estado: NÃO APROVADA**

Foi considerada a uniformização do cooldown de todas as magias executadas por AutoCast.

Após revisão, concluiu-se que a necessidade imediata era corrigir exclusivamente o delay inicial.

A alteração dos cooldowns foi retirada do escopo.

---

# 12. Casos de gameplay de referência

## GD-001 — Chefe resistente a redução de cura

Um chefe possui:

`HealingReduction`

Ele pode receber amplificadores de cura, mas rejeita fontes classificadas como redutoras.

Esse comportamento permite criar inimigos resistentes a estratégias específicas, sem aumentar artificialmente seus atributos.

## GD-002 — Criatura com cura invariável

Uma criatura possui:

`HealingAmplification | HealingReduction`

Ela rejeita fontes classificadas com qualquer uma dessas duas categorias.

O comportamento simétrico é construído pela combinação explícita de imunidades.

Não existe uma categoria guarda-chuva específica para essa finalidade.

## GD-003 — Bênção da Piedade

Um StatusEffect possui:

- +20% de cura recebida.
- −10% de ataque.

Classificação:

`HealingAmplification`

Um chefe imune a `HealingReduction` aceita a bênção integralmente.

Isso cria uma escolha estratégica: aumentar a recuperação do chefe em troca de reduzir sua capacidade ofensiva.

A interação é possível porque a imunidade avalia a classificação da fonte, e não seus efeitos matemáticos individuais.

## GD-004 — Armadura Invencível do Sangue

Um equipamento possui:

**Passiva A:** AutoCast periódico que aplica `Poison`.

**Passiva B:** bônus elevado de defesa.

O jogador recebe um StatusEffect imunizante que concede `Poison`.

Consequências:

1. O StatusEffect venenoso já aplicado é removido.
2. Novas tentativas de aplicar o veneno são rejeitadas enquanto a imunidade persistir.
3. A passiva de defesa permanece funcionando.
4. A passiva AutoCast somente é suprimida se suas próprias `ImmunityTags` forem incompatíveis.
5. Quando a imunidade termina, novas aplicações de veneno tornam-se possíveis.

O exemplo demonstra a independência entre equipamento, passiva emissora, magia e StatusEffect produzido.

## GD-005 — Aura venenosa contra inimigos

Uma passiva AutoCast executa uma magia em área que afeta somente o layer `Enemies`.

A magia aplica um StatusEffect classificado como `Poison`.

O personagem emissor não precisa possuir imunidade a `Poison` para evitar o efeito, pois não é um alvo elegível.

A imunidade de um inimigo atingido será avaliada individualmente.

---

# 13. Estado da implementação

| Componente | Estado |
|---|---|
| Taxonomia inicial de ImmunityTags | Definida conceitualmente |
| Correspondência declarativa | Design confirmado |
| Atomicidade de fontes imunizantes | Design confirmado |
| Agregação de múltiplas imunidades | Design confirmado |
| Bloqueio de novos StatusEffects | Implementação pendente |
| Remoção de StatusEffects incompatíveis | Implementação pendente |
| Supressão de passivas | Implementação pendente |
| Reativação de passivas | Implementação pendente |
| Filtragem individual de auras | Implementação pendente |
| Validação estrutural de fontes imunizantes | Implementação pendente |
| Validação semântica de CombatMods | Dívida técnica |
| Delay inicial do AutoCast | Corrigido, conforme confirmação do desenvolvedor |
| Cooldowns do AutoCast | Fora do escopo desta etapa |
| Testes de regressão das imunidades | Pendentes |

---

# 14. Próxima etapa aprovada para desenvolvimento

A implementação deverá começar pela representação das imunidades nas definições de fontes.

### Etapa 1 — Estrutura de dados

Criar a representação de `ImmunityTags` e adicionar às definições:

- Tags de suscetibilidade.
- Imunidades concedidas.

Implementar a validação estrutural da atomicidade.

### Etapa 2 — Runtime de imunidades

Implementar o registro e a agregação das fontes imunizantes.

O conjunto efetivo de imunidades deve ser derivado das fontes válidas e ativas.

### Etapa 3 — Integração com StatusEffects

Implementar:

- Bloqueio de novas aplicações.
- Remoção de efeitos incompatíveis.
- Feedback de imunidade.
- Reavaliação quando imunidades forem adquiridas ou perdidas.

### Etapa 4 — Integração com passivas

Implementar:

- Supressão de fontes convencionais incompatíveis.
- Preservação das instâncias associadas a equipamentos.
- Reativação quando a incompatibilidade desaparecer.
- Interrupção de processamento periódico.
- Reconstrução determinística do estado efetivo.

### Etapa 5 — Auras e testes

Integrar a avaliação por receptor às auras Real-Time e às contribuições registradas no contexto Turn-Based.

Validar as interações entre múltiplas fontes, mudanças de equipamento, StatusEffects temporários e AutoCast.

---

# 15. Invariantes do sistema

As seguintes regras constituem o contrato arquitetural do sistema de imunidades.

**INV-001 — Autoridade declarativa**

Somente as `ImmunityTags` declaradas determinam a suscetibilidade de uma fonte.

**INV-002 — Atomicidade da avaliação**

Uma fonte incompatível é bloqueada integralmente.

**INV-003 — Exclusividade das fontes imunizantes**

Uma fonte que concede imunidades não contém outros efeitos de gameplay nem tags de suscetibilidade.

**INV-004 — Coexistência de imunidades**

Fontes imunizantes não bloqueiam umas às outras.

**INV-005 — Agregação por existência**

Uma imunidade permanece efetiva enquanto pelo menos uma fonte válida continuar concedendo-a.

**INV-006 — Independência das fontes**

Remover uma fonte não remove imunidades concedidas por outras.

**INV-007 — StatusEffects são removidos**

StatusEffects incompatíveis são rejeitados ou removidos, sem restauração posterior automática.

**INV-008 — Passivas são suprimidas**

Passivas incompatíveis permanecem associadas às suas fontes enquanto estas existirem, podendo ser reativadas.

**INV-009 — Equipamento independente**

Imunidades não impedem equipar itens e não suprimem automaticamente todas as passivas de um equipamento.

**INV-010 — Ausência de herança automática**

Passivas, magias e StatusEffects produzidos por elas não herdam automaticamente suas respectivas `ImmunityTags`.

**INV-011 — Elegibilidade antes de imunidade**

Somente receptores elegíveis devem ser avaliados para aplicação de um efeito.

**INV-012 — Reconstrução determinística**

O estado efetivo das imunidades e das passivas não depende da ordem incidental de inicialização dos componentes.

**INV-013 — AutoCast reinicia seu ciclo**

Ativação, reativação ou reconstrução de uma passiva AutoCast iniciam um novo intervalo completo antes da primeira tentativa.

---

# 16. Conclusão

O sistema de imunidades de Harvest of Shadows será baseado em três conceitos independentes:

**Classificação:** determina quais fontes podem ser bloqueadas.

**Concessão:** determina quais imunidades um personagem possui.

**Resolução:** determina se uma fonte convencional pode produzir seus efeitos sobre determinado receptor.

A atomicidade das fontes imunizantes elimina a necessidade de prioridades cronológicas ou algoritmos de resolução de conflitos entre imunidades.

A classificação declarativa preserva a liberdade do designer para construir fontes compostas, incluindo efeitos com benefícios e penalidades simultâneos.

A distinção entre remoção de StatusEffects e supressão de passivas mantém o ciclo de vida adequado a cada sistema.

**O próximo marco é implementar a estrutura de dados e a validação estrutural, preservando integralmente estas invariantes.**

**Fim do Design Log — v0.56**