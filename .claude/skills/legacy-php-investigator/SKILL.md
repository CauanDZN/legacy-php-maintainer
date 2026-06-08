---
name: legacy-php-investigator
description: Analisa automaticamente estrutura, padrões e dependências de sistemas PHP legados antes de qualquer implementação.
---

# Legacy PHP Investigator

Skill para **investigar a estrutura e padrões de um sistema PHP legado** antes de implementar qualquer funcionalidade.

## O que esta Skill faz

- Mapeia estrutura do projeto
- Identifica padrões arquiteturais
- Detecta padrões de codificação
- Busca implementações semelhantes
- Gera relatório de análise

## Quando usar

Use `/legacy-php-investigator` quando:

- Estiver começando em um projeto novo
- Precisar entender a estrutura antes de codificar
- Quiser mapear dependências de uma funcionalidade
- Quiser encontrar código semelhante para copiar padrão
- Precisar de relatório de impacto antes de implementar

## Exemplo de Uso

### Cenário 1: Investigar Nova Funcionalidade

```
/legacy-php-investigator

Preciso adicionar um novo sistema de notificações por email. 
Antes de codificar, investigue se existe algo similar no projeto.
```

Resposta esperada:
- Busca por "email", "notif", "enviar"
- Identificação de padrão atual (se houver)
- Mapeamento de onde as notificações existentes são criadas
- Recomendação de onde adicionar o novo código
- Código exemplo reutilizando padrão

### Cenário 2: Entender Estrutura de Um Módulo

```
/legacy-php-investigator

Investigue o módulo de pedidos. Quero entender:
- Como é a estrutura?
- Quais controllers?
- Quais models/classes?
- Como é o banco de dados?
- Quais telas?
```

Resposta esperada:
- Árvore de arquivos do módulo
- Controllers encontrados
- Classes/funções principais
- Schema do banco de dados
- Fluxo principal de uso

### Cenário 3: Mapear Dependências

```
/legacy-php-investigator

Quero deletar a função `validarPagamento()`. Ela é usada 
em quantos lugares? Qual o impacto?
```

Resposta esperada:
- Lista completa de quem chama a função
- Análise de cada chamada
- Risco de remoção
- Alternativas

## Estrutura de Resposta

Esta skill sempre responde com:

```markdown
## Investigação: [Título]

### Estrutura Encontrada
[Descrição da arquitetura]

### Arquivos Principais
- arquivo1.php — descrição
- arquivo2.php — descrição

### Padrões Identificados
- Padrão 1: descrição
- Padrão 2: descrição

### Implementações Semelhantes
- arquivo3.php:linha — descrição
- arquivo4.php:linha — descrição

### Dependências
- Classe/Função depende de: [lista]

### Recomendação
[Como proceder]

### Análise de Risco
[Riscos detectados]
```

## Investigação Automática Inclusa

Quando ativada, sempre realiza:

### 1. Análise de Estrutura
- Identifica padrão arquitetural (MVC, monolítico, etc)
- Localiza diretórios principais
- Mapeia convenção de nomes

### 2. Busca de Similares
- Procura funções com nome semelhante
- Procura classes semelhantes
- Procura controllers com padrão similar
- Procura queries SQL semelhantes
- Procura telas/views semelhantes

### 3. Detecção de Versão
- Verifica composer.json
- Detecta namespaces
- Detecta type hints
- Avalia compatibilidade

### 4. Análise de Banco de Dados
- Tenta entender schema
- Identifica padrão de queries
- Detecta ORMs ou query builders

### 5. Mapeamento de Dependências
- Rastreia chamadas de função
- Identifica imports/requires
- Detecta acoplamento

## Exemplo de Output

```
## Investigação: Sistema de Pedidos

### Estrutura Encontrada
- Arquitetura MVC monolítica
- Controllers em /web/controllers/
- Models em /web/models/ (classes com queries inline)
- Views em /templates/

### Arquivos Principais
- PedidoController.php — gerencia fluxo de pedidos
- Pedido.php — classe model com queries
- pedido_form.php — formulário de entrada

### Padrões Identificados
- Padrão de Query: $db->query("SELECT...") em cada model
- Padrão de Validação: if(!$valor) throw new Exception(...)
- Padrão de View: includes simples, sem template engine

### Implementações Semelhantes
- Sistema de Cliente usa mesmo padrão (ClienteController.php:45)
- Sistema de Produto usa mesma validação (Produto.php:120)

### Dependências
- PedidoController depende de: Pedido, PedidoItem, Cliente
- Pedido depende de: Database, validacao/helpers

### Recomendação
Use o mesmo padrão do ClienteController para novo módulo.
Crie Pedido.php seguindo PedidoController.php:45 como referência.

### Análise de Risco
- Baixo acoplamento entre controllers e models
- Alto acoplamento entre model e queries
- Risco: Modificar Pedido.php pode quebrar múltiplos controllers
```

## Princípios

1. **Investigação Obrigatória** — Nunca pule a análise
2. **Relatório Antes de Código** — Sempre entrega análise antes
3. **Reutilização Identificada** — Aponta padrão a copiar
4. **Dependências Mapeadas** — Mostra impacto antes
5. **Zero Assunções** — Sempre verifica em vez de assumir

## Diferença entre Skills

- **legacy-php-maintainer** — Para quando você JÁ sabe o que fazer
- **legacy-php-investigator** — Para quando você PRECISA entender antes

Use investigador primeiro, depois maintainer para implementar.

## Não é pra

- ❌ Executar código
- ❌ Modificar arquivos
- ❌ Criar código
- ❌ Tomar decisões por você

É puramente análise e mapeamento.
