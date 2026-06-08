# Exemplo: Mapear Dependências Antes de Deletar

## Cenário

Você encontrou uma função `validarPagamento()` que parece não estar sendo usada há anos. Antes de deletá-la, quer saber:

- Onde ela é chamada?
- Quem depende dela?
- Qual o impacto de remover?

## Como usar a Skill

```
/legacy-php-investigator

Quero deletar a função `validarPagamento()` em pagamento.php:67.
Antes de remover, mapeie todas as dependências.
Onde mais ela é usada? Qual o risco?
```

## Resposta Esperada

```markdown
## Investigação: Dependências de validarPagamento()

### Função em Questão
```php
// pagamento.php:67
function validarPagamento($valor, $metodo) {
    if ($valor <= 0) return false;
    if (!in_array($metodo, ['cartao', 'boleto'])) return false;
    return true;
}
```

### Chamadas Encontradas

**1. PedidoController.php:145** (CHAMADA ATIVA)
```php
if (validarPagamento($pedido->valor, $pedido->metodo)) {
    $pedido->processar();
}
```
- Status: ATIVA — usado em fluxo de criar pedido
- Impacto: ALTO — deletar quebra criação de pedido

**2. AdminController.php:234** (CHAMADA ATIVA)
```php
$pedidos = array_filter($pedidos, function($p) {
    return validarPagamento($p->valor, $p->metodo);
});
```
- Status: ATIVA — usado em filtro de pedidos válidos
- Impacto: MÉDIO — teria que recriar filtro

**3. relatorio.php:456** (CHAMADA INATIVA?)
```php
// $validados = array_filter($pedidos, 'validarPagamento');
```
- Status: COMENTADA — não está sendo usada
- Impacto: BAIXO — já foi desativada

**4. testes_antigos.php:123** (CHAMADA EM TESTE)
```php
function testValidarPagamento() {
    assertTrue(validarPagamento(100, 'cartao'));
}
```
- Status: TESTE — arquivo aparentemente legado
- Impacto: NENHUM — deletar função, deletar teste também

### Resumo de Dependências

| Arquivo | Linha | Uso | Status | Impacto |
|---------|-------|-----|--------|---------|
| PedidoController.php | 145 | Validação de pedido | Ativo | ALTO |
| AdminController.php | 234 | Filtro de pedidos | Ativo | MÉDIO |
| relatorio.php | 456 | Comentado | Inativo | BAIXO |
| testes_antigos.php | 123 | Teste | Legado | NENHUM |

### Análise de Risco

**🔴 NÃO DELETE**

Razões:
1. Usada em 2 lugares ativos (PedidoController, AdminController)
2. Deletar quebra fluxo de criação de pedido
3. Penalidade de produção é alta

### Alternativas Seguras

**Opção 1: Manter Como Está** (RECOMENDADO)
- Função está funcionando
- Não está causando problemas
- Deixe para futuro
- Esforço: 0

**Opção 2: Refatorar com Cuidado**
- Copie lógica para PedidoController:145
- Atualize AdminController:234 para novo método
- Delete função após confirmar
- Esforço: ALTO
- Risco: MÉDIO

**Opção 3: Marcar Como Legado**
```php
/**
 * @deprecated — Usar Pedido::validar() em seu lugar
 * @see Pedido::validar()
 */
function validarPagamento($valor, $metodo) {
    // ... código
}
```
- Esforço: MÍNIMO
- Risco: BAIXO
- Permite remover depois

### Recomendação Final

**Não delete por agora.**

Se quiser remover no futuro:
1. Implemente `Pedido::validar()` com mesma lógica
2. Atualize PedidoController:145
3. Atualize AdminController:234
4. Delete `validarPagamento()`
5. Delete teste legado

Isso é refatoração de 1-2 horas, não urgente.
```

## Proveito

Dessa forma você:
- ✅ Evita quebrar produção deletando função usada
- ✅ Identifica quem realmente depende
- ✅ Entende risco antes de agir
- ✅ Pode planejar refatoração segura
- ✅ Não faz mudança sem dados

## Variação: Atualizar Assinatura de Função

```
/legacy-php-investigator

Quero adicionar um parâmetro à função `processarPagamento()`:
adicionar `$tentativas = 1`. Onde ela é chamada?
Quebra compatibilidade?
```

Resposta esperada:
- Lista todos os callers
- Mostra assinatura em cada lugar
- Avalia se mudança é backwards-compatible
- Recomenda ter parâmetro opcional
- Mostra todos os callsites que precisam atualizar

---

**Use investigador SEMPRE antes de remover ou alterar assinaturas.**
