# Exemplo: Investigar Novo Módulo Antes de Implementar

## Cenário

Você precisa criar um novo sistema de **Cupons/Vouchers** em um projeto PHP legado. Antes de começar a codar, você quer entender:

- Como o projeto estrutura funcionalidades?
- Existem sistemas semelhantes (como desconto, promoção)?
- Qual padrão de arquitetura seguir?
- Como fazer queries neste projeto?
- Qual padrão de validação?

## Como usar a Skill

```
/legacy-php-investigator

Preciso implementar um novo módulo de Cupons/Vouchers.
Antes de codificar, investi gue:

1. Como o projeto estrutura módulos semelhantes (desconto, promoção)?
2. Qual padrão de validação é usado?
3. Qual padrão de queries?
4. Como são criados formulários?
5. Onde devo adicionar o novo código?

Prefiro copiar padrão existente a criar novo.
```

## Resposta Esperada

```markdown
## Investigação: Implementar Módulo de Cupons

### Estrutura do Projeto

```
projeto/
├── web/
│   ├── controllers/
│   │   ├── DescontoController.php
│   │   ├── PromocaoController.php
│   │   └── ProdutoController.php
│   ├── models/
│   │   ├── Desconto.php
│   │   ├── Promocao.php
│   │   └── Produto.php
│   └── views/
│       ├── desconto_list.php
│       ├── desconto_form.php
│       ├── promocao_list.php
│       └── promocao_form.php
├── database/
│   ├── schema.sql (DDL)
│   └── dados.sql (seed)
└── config/
    └── database.php
```

Padrão MVC monolítico com separação clara:
- Controllers fazem validação e fluxo
- Models encapsulam queries
- Views renderizam HTML

### Padrão de Controller (copie este)

```php
// web/controllers/DescontoController.php
class DescontoController {
    public function listar() {
        $desconto = new Desconto();
        $lista = $desconto->obterTodos();
        require 'views/desconto_list.php';
    }
    
    public function editar($id) {
        $desconto = new Desconto();
        $item = $desconto->obterPorId($id);
        
        if ($_POST) {
            $desconto->descricao = $_POST['descricao'];
            $desconto->percentual = $_POST['percentual'];
            $desconto->salvar();
            header("Location: ?action=listar");
        }
        
        require 'views/desconto_form.php';
    }
}
```

### Padrão de Model (copie este)

```php
// web/models/Desconto.php
class Desconto {
    public $id;
    public $descricao;
    public $percentual;
    
    public function obterTodos() {
        $sql = "SELECT * FROM desconto ORDER BY id DESC";
        return $this->executar($sql);
    }
    
    public function obterPorId($id) {
        $sql = "SELECT * FROM desconto WHERE id = " . (int)$id;
        $resultado = $this->executar($sql);
        return count($resultado) > 0 ? $resultado[0] : null;
    }
    
    public function salvar() {
        if (!$this->descricao) {
            throw new Exception("Descrição é obrigatória");
        }
        
        if ($this->id) {
            $sql = "UPDATE desconto SET descricao = '{$this->descricao}', 
                    percentual = {$this->percentual} WHERE id = {$this->id}";
        } else {
            $sql = "INSERT INTO desconto (descricao, percentual) 
                    VALUES ('{$this->descricao}', {$this->percentual})";
        }
        
        return Database::executar($sql);
    }
    
    private function executar($sql) {
        return Database::query($sql);
    }
}
```

### Padrão de Validação

Encontrado em 3 lugares:
1. **Controller** — Validação básica de preenchimento
2. **Model** — Validação de regras de negócio
3. **Banco** — Constraints e triggers

Padrão: if (!$valor) throw new Exception("msg")

### Padrão de View/Formulário

```html
<!-- web/views/desconto_form.php -->
<form method="POST" action="?action=editar&id=<?=$item->id?>">
    <label>Descrição:</label>
    <input name="descricao" value="<?=$item->descricao?>" required>
    
    <label>Percentual:</label>
    <input type="number" name="percentual" value="<?=$item->percentual?>">
    
    <button type="submit">Salvar</button>
</form>
```

### Padrão de Queries

Não usa ORM. Queries diretas com:
- PDO (se houver)
- ou mysqli (se houver)
- ou conexão customizada

SQL inline nas models, não em arquivo separado.

### Implementações Semelhantes para Copiar

**Desconto** (DescontoController.php, Desconto.php)
- Tem lista, editar, deletar
- Usa validação simples
- Padrão perfeito para Cupom

**Promoção** (PromocaoController.php, Promocao.php)
- Mais complexa (data_inicio, data_fim)
- Pode servir como referência se cupom tiver validade

**Produto** (ProdutoController.php, Produto.php)
- CUIDADO — usar como referência
- Código mais antigo, validação menos consistente

### Recomendação Implementação Cupom/Voucher

**Passo 1: Criar tabela**
```sql
CREATE TABLE cupom (
    id INTEGER PRIMARY KEY AUTO_INCREMENT,
    codigo VARCHAR(20) NOT NULL UNIQUE,
    desconto_percentual DECIMAL(5,2),
    desconto_fixo DECIMAL(10,2),
    data_criacao DATETIME DEFAULT CURRENT_TIMESTAMP,
    data_expiracao DATE,
    ativo BOOLEAN DEFAULT 1
);
```

**Passo 2: Criar modelo Cupom.php**
- Copie de DescontoController.php
- Adapte para campos de cupom
- Adicione validação de código único
- Adicione validação de data_expiracao

**Passo 3: Criar controller CupomController.php**
- Copie de DescontoController.php
- Métodos: listar(), editar(), deletar()

**Passo 4: Criar views**
- cupom_list.php — lista cupons com filtros
- cupom_form.php — criar/editar cupom

### Dependências
- Database (config/database.php) — necessária
- Tabela 'cupom' — criar antes
- Sem dependências de outros módulos (baixo acoplamento, bom!)

### Análise de Risco
- Baixo risco — novo módulo isolado
- Nenhum código existente será tocado
- Apenas adições
- Padrão já existe (basta copiar)
- Compatível com PHP 5.6+

### Próximos Passos
1. Usar `/legacy-php-maintainer` com este código modelo
2. Implementar Cupom.php copiando Desconto.php
3. Implementar CupomController.php copiando DescontoController.php
4. Testar manualmente antes de integrar com carrinho
```

## Proveito

Dessa forma você:
- ✅ Entende o projeto antes de codificar
- ✅ Copia padrão existente (menos erros)
- ✅ Identifica risco antes
- ✅ Sabe exatamente onde colocar código
- ✅ Não inventa abstrações desnecessárias
