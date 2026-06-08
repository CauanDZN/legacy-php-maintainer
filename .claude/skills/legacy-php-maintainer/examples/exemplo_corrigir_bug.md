# Exemplo: Corrigir Bug em Função Existente

## Cenário

Você tem um sistema legado em PHP 5.6 e descobriu um bug na função de cálculo de desconto:

```php
// desconto.php (linha 45)
function calcularDesconto($valor, $percentual) {
    $resultado = $valor * ($percentual / 100);
    return $resultado;
}
```

Problema: A função deveria retornar o valor COM desconto aplicado, não apenas o desconto. Mas mudar isso pode quebrar outras partes do código.

## Como usar a Skill

```
/legacy-php-maintainer

Encontrei um bug na função `calcularDesconto()` em desconto.php:45.
Ela retorna apenas o valor do desconto, não o valor final com desconto aplicado.
Preciso corrigir, mas sem quebrar código existente.
```

## Resposta Esperada

```markdown
## Fluxo Atual

A função `calcularDesconto($valor, $percentual)` em desconto.php:45:
- Calcula o desconto: $valor * ($percentual / 100)
- Retorna apenas o desconto (ex: 100 * 10 = 10, retorna 10)

Callers fazem assim:
```php
$desconto = calcularDesconto(100, 10);
$total = 100 - $desconto;  // Calculam manualmente
```

## Arquivos Envolvidos
- desconto.php:45 — função calcularDesconto()
- carrinho.php:123 — usa calcularDesconto() para cálculo de total
- pedido.php:87 — usa calcularDesconto() para preview
- relatorio.php:245 — usa calcularDesconto() para análise

## Implementações Semelhantes
- taxas.php:89 — calcularTaxa() tem mesmo padrão (retorna só a taxa)
- frete.php:112 — calcularFrete() também retorna só o frete

Padrão atual do projeto: funções de cálculo retornam apenas a **parcela**, 
não o total aplicado.

## Impacto da Alteração

Se mudarmos `calcularDesconto()` para retornar o total com desconto:
- ❌ QUEBRA 3 arquivos que fazem `$total = valor - desconto`
- ❌ QUEBRA cálculo de preview em pedido.php
- ❌ QUEBRA relatório que espera só o desconto

## Riscos Identificados
- Risco 1: Pode haver outras chamadas que não encontramos com grep
- Risco 2: Banco de dados pode ter valores armazenados esperando o padrão antigo
- Risco 3: Testes (se houver) podem estar validando comportamento antigo

## Implementação Proposta

**Opção 1: Criar nova função (RECOMENDADO)**
```php
// desconto.php
function calcularDesconto($valor, $percentual) {
    // Mantém compatibilidade — retorna só o desconto
    return $valor * ($percentual / 100);
}

function calcularValorComDesconto($valor, $percentual) {
    // Nova função com nome claro
    $desconto = calcularDesconto($valor, $percentual);
    return $valor - $desconto;
}
```

Depois atualizamos os callers gradualmente:
```php
// carrinho.php:123 (antes)
$desconto = calcularDesconto(100, 10);
$total = 100 - $desconto;

// carrinho.php:123 (depois)
$total = calcularValorComDesconto(100, 10);
```

**Opção 2: Adicionar parâmetro opcional**
```php
function calcularDesconto($valor, $percentual, $retornarComDesconto = false) {
    $desconto = $valor * ($percentual / 100);
    return $retornarComDesconto ? ($valor - $desconto) : $desconto;
}
```

Menos seguro (ambiguidade), mas sem novas funções.

## Plano de Rollback
1. Revert dos commits que adicionaram `calcularValorComDesconto()`
2. Revert dos arquivos que foram atualizados para usar a nova função
3. Sistema volta ao estado anterior automaticamente
