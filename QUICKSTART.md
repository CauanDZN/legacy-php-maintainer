# Quick Start Guide

Comece a usar Legacy PHP Maintainer em **5 minutos**.

## 1. Copie os Arquivos

```bash
# Em seu projeto PHP legado
git clone https://github.com/seu-usuario/legacy-php-maintainer.git temp
cp temp/CLAUDE.md ./
cp temp/README.md ./README.legacy-php-maintainer.md
cp -r temp/.claude ./

# Limpe
rm -rf temp
```

## 2. Verifique a Estrutura

```bash
ls -la CLAUDE.md
ls -la .claude/skills/
```

Pronto! Claude Code agora lê automaticamente `CLAUDE.md`.

## 3. Use as 2 Skills

### A. Investigar (sempre use primeiro)

```
/legacy-php-investigator

Investigue: [o que você quer entender]
```

**Exemplos:**
- "Investigue como o projeto estrutura controllers"
- "Mapeie todas as chamadas da função processarPagamento()"
- "Onde são criadas notificações neste projeto?"

### B. Implementar (depois que entender)

```
/legacy-php-maintainer

Implemente: [o que você quer fazer]
```

**Exemplos:**
- "Corrija o bug em processarPagamento() sem quebrar callers"
- "Adicione validação de email no cadastro seguindo padrão existente"
- "Integre novo gateway de pagamento copiando padrão atual"

## 4. Padrão de Trabalho

Para QUALQUER tarefa:

1. **INVESTIGUE**
   ```
   /legacy-php-investigator
   [sua tarefa]
   ```
   → Lê output, entende estrutura

2. **IMPLEMENTE**
   ```
   /legacy-php-maintainer
   [sua tarefa com contexto aprendido]
   ```
   → Claude gera código seguro

## Exemplos Rápidos

### Bug Fix

```
/legacy-php-investigator
Função calcularDesconto() está retornando valor errado.
Onde ela é usada?

// [Claude mapeia dependências]

/legacy-php-maintainer
Corrija calcularDesconto() sem quebrar os 3 callers encontrados.
Qual é a opção mais segura?
```

### Novo Feature

```
/legacy-php-investigator
Preciso adicionar sistema de cupons. Existe algo similar (desconto, promoção)?
Qual padrão copiar?

// [Claude mostra padrão DescontoController.php]

/legacy-php-maintainer
Implemente novo módulo Cupom copiando padrão de DescontoController.
Use mesma estrutura de banco, validação, views.
```

### Entender Fluxo

```
/legacy-php-investigator
Qual é o fluxo completo de uma venda desde carrinho até pedido criado?
Mostre arquivos envolvidos e queries.

// [Claude mapeia tudo]
// Agora você entende como integrar novo sistema
```

## Opções de Uso

### Opção 1: Integrado no Projeto (Recomendado)

```bash
# Coloque os arquivos na raiz do seu projeto
CLAUDE.md
.claude/skills/legacy-php-maintainer/
.claude/skills/legacy-php-investigator/

# Sempre que abre Claude Code nesta pasta, as Skills estão disponíveis
```

### Opção 2: Global (Todos os Projetos)

```bash
# Coloque em ~/.claude/skills/ (seu usuário)
~/.claude/skills/legacy-php-maintainer/
~/.claude/skills/legacy-php-investigator/

# Pode usar em qualquer projeto PHP
```

### Opção 3: Usando Manualmente (Sem Skills)

Se Skills não funcionarem:

1. Copie conteúdo de `CLAUDE.md`
2. Cole no início do seu prompt:
   ```
   [conteúdo de CLAUDE.md]
   
   Minha tarefa: [seu prompt]
   ```

## Primeiros Passos

### Passo 1: Teste a Detecção

```
/legacy-php-investigator

Qual versão PHP este projeto usa?
Qual é a estrutura (MVC, monolítico)?
Quais são os padrões principais?
```

Claude deve responder com:
- Versão PHP detectada
- Estrutura de diretórios
- Padrão de codificação

### Passo 2: Encontre Padrão Similar

```
/legacy-php-investigator

Este projeto tem alguma funcionalidade similar à [sua feature]?
Onde está? Como é implementada?
Qual arquivo usar como template?
```

### Passo 3: Implemente Usando Padrão

```
/legacy-php-maintainer

Baseado no padrão encontrado em [arquivo],
implemente [sua feature] seguindo exatamente o mesmo padrão.
Gere apenas código que copia o padrão, sem abstrações novas.
```

## Checklist de Uso

Antes de começar:

- [ ] CLAUDE.md está em `.` (raiz do projeto)
- [ ] `.claude/skills/` existe com as 2 skills
- [ ] Claude Code foi reiniciado
- [ ] Você entende estrutura do projeto (rode investigador primeiro)
- [ ] Você sabe que mudanças grandes precisam quebrar em pequenas partes

## Problemas Comuns

### "A Skill não aparece"

```bash
1. Reinicie Claude Code completamente
2. Verifique .claude/skills/ existe
3. Se ainda não, use CLAUDE.md manualmente no prompt
```

### "Claude está ignorando CLAUDE.md"

```bash
1. Copie o conteúdo de CLAUDE.md
2. Cole no início do seu prompt
3. Use manualmente como contexto
```

### "Claude não encontra código similar"

```bash
/legacy-php-investigator

Não encontrou? Faça busca manual:
grep -r "palavra-chave" --include="*.php"

Mostre para Claude o resultado.
```

## Próximas Leituras

1. **README.md** — Visão geral completa
2. **CLAUDE.md** — Regras detalhadas
3. **TROUBLESHOOTING.md** — Problemas específicos
4. **CONTRIBUTING.md** — Como melhorar o projeto

## Dicas de Ouro

### ✅ Sempre Investigar Primeiro

```
✅ BOM:
/legacy-php-investigator [busca por padrão]
/legacy-php-maintainer [implementação com padrão entendido]

❌ RUIM:
/legacy-php-maintainer [implementação sem entender]
```

### ✅ Seja Específico

```
✅ BOM:
"Onde calloc() é usado no projeto? Mostre arquivo e linha."

❌ RUIM:
"Procure por padrões similares"
```

### ✅ Mostre o Que Encontrou

```
✅ BOM:
"Encontrei padrão em DescontoController.php:145. 
Siga este exatamente."

❌ RUIM:
"Siga padrão MVC"
```

### ✅ Teste Sempre

```bash
# Depois que Claude gera código:
1. Copie o arquivo
2. Rode função em teste manual
3. Verifique todos os callers
4. Confirma com Claude se OK
```

## Uma Tarefa Completa do Início ao Fim

**Objetivo:** Adicionar campo "observações" no cadastro de clientes

### 1. Investigar

```
/legacy-php-investigator

Como o formulário de cliente é implementado?
Onde estão controllers, views, validações?
Como funciona save de cliente?
```

→ Claude mostra ClienteController.php, Cliente.php, cliente_form.php

### 2. Entender Banco

```
/legacy-php-investigator

Qual é a estrutura da tabela cliente no banco?
Como adiciono novo campo?
Há migrations ou é manual?
```

→ Claude mostra schema e como adicionar coluna

### 3. Implementar no Banco

```bash
# Você executa manualmente:
ALTER TABLE cliente ADD COLUMN observacoes TEXT;
```

### 4. Implementar no Model

```
/legacy-php-maintainer

Na classe Cliente.php, adicione suporte ao campo observacoes.
Siga exatamente o padrão dos outros campos.
Mantenha assinatura igual.
```

→ Claude adiciona $observacoes, getters/setters

### 5. Implementar na View

```
/legacy-php-maintainer

No formulário cliente_form.php, adicione textarea para observacoes.
Siga exatamente o padrão de outros campos.
```

→ Claude copia HTML do padrão existente

### 6. Implementar no Controller

```
/legacy-php-maintainer

No ClienteController, faça save de observacoes no save().
Mantenha mesmo padrão de outros campos.
```

→ Claude adapta exatamente como os outros campos

### 7. Pronto!

Campo adicionado, nenhum código legado quebrado, padrão mantido.

---

## Suporte

Encontrou problema?

1. Veja **TROUBLESHOOTING.md**
2. Abra uma Issue no GitHub
3. Contribua com sua solução

---

**Bem-vindo! Boa sorte com seu legado PHP! 🚀**
