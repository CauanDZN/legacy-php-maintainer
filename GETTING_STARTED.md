# Getting Started — Legacy PHP Maintainer

Bem-vindo! Este é o guia mais rápido para começar.

## 🎯 Em 3 Passos

### Passo 1: Copie os Arquivos (30 segundos)

```bash
# Se tem um projeto PHP legado
cd seu-projeto-legado

# Copie os arquivos
cp CLAUDE.md ./
cp -r .claude/ ./
```

### Passo 2: Reinicie Claude Code

- Feche Claude Code
- Abra novamente
- Pronto! Configurado

### Passo 3: Use as Skills

Agora você tem:

```
/legacy-php-investigator  → Entender código
/legacy-php-maintainer    → Implementar com segurança
```

**Exemplo:**

```
/legacy-php-investigator

Como o formulário de cliente é implementado?
Onde estão controllers e models?
```

Claude vai mapear a estrutura para você.

---

## 🚀 Seu Primeiro Uso

### Cenário: Adicionar Campo Novo

**Passo 1: Investigar**

```
/legacy-php-investigator

Como campos novos são adicionados neste projeto?
Exemplo: campo "observações" no cadastro de cliente.
Mostre exatamente o padrão.
```

Claude responde com:
- Onde está o formulário
- Como é salvo no banco
- Como é validado
- Qual padrão copiar

**Passo 2: Implementar**

```
/legacy-php-maintainer

Adicione campo "observações" ao cadastro de cliente.
Siga exatamente o padrão encontrado na investigação.
Nada de abstrações novas, copie o padrão.
```

Claude implementa:
- Alteração no banco
- Atualiza model
- Atualiza formulário
- Valida como os outros campos

**Pronto!** Seu novo campo está adicionado, seguindo padrão existente.

---

## 📖 Próxima Leitura Recomendada

Depois de usar uma vez:

1. **QUICKSTART.md** — Padrões recorrentes
2. **TROUBLESHOOTING.md** — Se algo não funcionar
3. **README.md** — Visão geral completa

---

## 🤔 Perguntas Comuns

### P: Preciso instalar algo?
**R:** Não. Só ter Claude Code instalado.

### P: Funciona com meu PHP legado?
**R:** Sim. PHP 5.6+ com testes ou sem testes.

### P: E se meu projeto é bem desorganizado?
**R:** `legacy-php-investigator` encontra padrões mesmo em código desorganizado.

### P: Posso usar com meu prompt pessoal?
**R:** Sim. CLAUDE.md é apenas configuração que se soma ao seu prompt.

### P: E se não funcionar?
**R:** Veja **TROUBLESHOOTING.md**

---

## 🎓 O Conceito

```
Sem Legacy PHP Maintainer:
você → Claude → "refatora tudo"

Com Legacy PHP Maintainer:
você → Claude → investi ga → respeita padrão → implementa
```

A diferença está em **forçar investigação antes de código**.

---

## 📋 Checklist Rápido

Antes de usar:

- [ ] Copiei CLAUDE.md para raiz do projeto
- [ ] Copiei .claude/skills/ para raiz do projeto
- [ ] Reiniciei Claude Code
- [ ] `/legacy-php-investigator` aparece (digite / e procure)

---

## 🎯 Padrão de Uso (sempre)

Para QUALQUER tarefa:

1. `/legacy-php-investigator` — entender
2. `/legacy-php-maintainer` — implementar

Nunca pule a investigação!

---

## 📚 Documentação Rápida

| Preciso | Arquivo | Tempo |
|---------|---------|-------|
| Começar YA | Este arquivo | 5 min |
| Rotina recorrente | QUICKSTART.md | 10 min |
| Algo não funciona | TROUBLESHOOTING.md | 5 min |
| Entender tudo | README.md | 20 min |
| Melhorar projeto | CONTRIBUTING.md | 15 min |

---

## 🆘 Algo não funcionou?

### Skill não aparece?

```
1. Reinicie Claude Code completamente
2. Verifique: ls -la .claude/skills/
3. Se still não: copie conteúdo de CLAUDE.md no prompt manualmente
```

### Claude ignorando CLAUDE.md?

```
Copie manualmente no seu prompt:
"Você é especialista em manutenção PHP legado.
Regras: [colar CLAUDE.md aqui]

Minha tarefa: [sua pergunta]"
```

### Mais problemas?

→ Veja **TROUBLESHOOTING.md**

---

## 🌟 Dica de Ouro

Seus primeiros 3 usos:

1. **Investigar estrutura** — "Como este projeto é organizado?"
2. **Adicionar campo novo** — Pequena mudança, siga padrão
3. **Corrigir pequeno bug** — Mantendo compatibilidade

Depois você terá domínio suficiente para qualquer tarefa.

---

## 🚀 Próximos Passos

1. ✅ **Agora**: Use `/legacy-php-investigator` no seu projeto
2. ⏭️ **Depois**: Leia QUICKSTART.md para rotinas
3. ⏭️ **Depois**: Customize CLAUDE.md com suas regras

---

## 💡 Um Exemplo Real Completo

**Objetivo:** Sistema de cupons em ERP legado PHP 5.6

### Passo 1: Investigar (5 min)

```
/legacy-php-investigator

Este projeto tem sistema de desconto. 
Mostre exatamente como é implementado.
Onde posso copiar padrão?
```

Claude mostra:
- DescontoController.php (como criar/editar)
- Desconto.php (como salvar e validar)
- desconto_form.php (como formulário)
- desconto_list.php (como listar)

### Passo 2: Entender Banco (2 min)

```
/legacy-php-investigator

Qual é o schema da tabela desconto?
Como seria a tabela cupom?
```

Claude mostra:
```sql
CREATE TABLE desconto (
    id INTEGER PRIMARY KEY,
    descricao VARCHAR(100),
    percentual DECIMAL(5,2)
);
```

Você cria:
```sql
CREATE TABLE cupom (
    id INTEGER PRIMARY KEY,
    codigo VARCHAR(20) UNIQUE,
    desconto_percentual DECIMAL(5,2),
    data_expiracao DATE,
    ativo BOOLEAN
);
```

### Passo 3: Implementar (15 min)

```
/legacy-php-maintainer

Copie padrão DescontoController.php para CupomController.php
Copie padrão Desconto.php para Cupom.php
Copie padrão de formulários para cupom_form.php

Mantenha EXATAMENTE o mesmo padrão, apenas adapte para cupom.
Sem abstrações novas, nenhuma criatividade.
```

Claude copia:
- CupomController.php (listar, editar, deletar)
- Cupom.php (model com validações)
- cupom_form.php (formulário)

### Resultado

Novo módulo de cupom criado em 20 minutos, 100% compatível com padrão existente, 0 bugs.

---

## ✨ Por Que Isso Funciona

```
ANTES (sem Legacy PHP Maintainer):
┌─────────────────┐
│  Você          │
│  "Cria cupom"  │
└────────┬────────┘
         │
┌────────▼────────┐
│  Claude        │
│  "Vou usar"     │
│  "Laravel"      │  ← ❌ Quebra PHP 5.6
│  "Traits"       │  ← ❌ Não existe padrão
│  "Type hints"   │  ← ❌ Incompatível
└──────────────────┘

DEPOIS (com Legacy PHP Maintainer):
┌─────────────────────┐
│  Você              │
│  "Investi gar"     │
└────────┬────────────┘
         │
┌────────▼────────────────────┐
│  Claude                    │
│  1. Encontra padrão        │ ← ✅ Investigação
│  2. Mostra onde copiar     │
└────────┬────────────────────┘
         │
┌────────▼────────────────────┐
│  Você                      │
│  "Implementar"             │
└────────┬────────────────────┘
         │
┌────────▼────────────────────┐
│  Claude                    │
│  1. Copia padrão           │ ← ✅ Seguro
│  2. Adapta para cupom      │ ← ✅ Compatível
│  3. Sem abstrações         │ ← ✅ Simples
│  4. Docum enta riscos      │ ← ✅ Seguro
└────────────────────────────┘
```

A magia está em **investigação obrigatória**.

---

## 🎯 Seu Objetivo Agora

1. ✅ Cópia os arquivos (3 min)
2. 🔄 Use `/legacy-php-investigator` (5 min)
3. 🔄 Use `/legacy-php-maintainer` (10 min)
4. ✅ Pronto!

**Tempo total: 20 minutos para seu primeiro feature completo.**

---

## 📞 Precisa de Ajuda?

- **Começar?** → Este arquivo
- **Problema?** → TROUBLESHOOTING.md
- **Explorar?** → README.md
- **Rotinas?** → QUICKSTART.md
- **Ajudar?** → CONTRIBUTING.md

---

## 🎉 Bem-vindo!

Você tem em mãos uma solução completa para desenvolver em PHP legado com segurança.

**Próximo passo:** Abra Claude Code no seu projeto e teste.

```
/legacy-php-investigator

Qual é a estrutura deste projeto?
Qual é o padrão principal de código?
```

Boa sorte! 🚀

---

**Versão: 1.0.0**  
**Última atualização: 2026-06-08**
