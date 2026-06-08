# Estrutura do Projeto

Guia sobre o que cada arquivo faz no Legacy PHP Maintainer.

## Visão Geral

```
legacy-php-maintainer/
├── 📄 README.md                      ← Comece AQUI
├── 📄 QUICKSTART.md                  ← Use em 5 minutos
├── 📄 CLAUDE.md                      ← Coloque na raiz do seu projeto
├── 📄 CHANGELOG.md                   ← Histórico de versões
├── 📄 PROJECT_STRUCTURE.md           ← Este arquivo
├── 📄 CONTRIBUTING.md                ← Como contribuir
├── 📄 TROUBLESHOOTING.md             ← Problemas comuns
├── 📄 LICENSE                        ← MIT License
├── .claude/
│   └── skills/
│       ├── legacy-php-maintainer/
│       │   ├── SKILL.md              ← Skill de implementação
│       │   └── examples/
│       │       ├── exemplo_corrigir_bug.md
│       │       └── [mais exemplos]
│       └── legacy-php-investigator/
│           ├── SKILL.md              ← Skill de investigação
│           └── examples/
│               ├── exemplo_novo_modulo.md
│               ├── exemplo_dependencias.md
│               └── [mais exemplos]
└── .github/                          ← (Opcional) Configs do GitHub
    ├── ISSUE_TEMPLATE/
    └── pull_request_template.md
```

## Arquivos Principais

### 📄 README.md

**O quê:** Guia principal do projeto  
**Para quem:** Novos usuários, visitantes  
**Conteúdo:**
- Visão geral
- Recursos
- Início rápido
- Exemplos de uso
- FAQ
- Contribuição

**Ação:** Comece aqui se nunca usou

---

### 📄 QUICKSTART.md

**O quê:** Começar em 5 minutos  
**Para quem:** Pessoas impacientes, já entende legado  
**Conteúdo:**
- Copiar arquivos (3 linhas)
- Usar as 2 Skills (código)
- Primeiros passos
- Checklist
- Uma tarefa completa

**Ação:** Leia se quer usar HOJE

---

### 📄 CLAUDE.md

**O quê:** Configuração automática  
**Para quem:** Seu projeto PHP legado  
**Conteúdo:**
- Princípios fundamentais
- Detecção de versão PHP
- Investigação obrigatória
- Estrutura de resposta
- Compatibilidade por versão
- Regras sobre testes, refactoring, etc

**Ação:** Coloque este arquivo na raiz do seu projeto

```bash
seu-projeto-legado/
├── CLAUDE.md          ← Coloque aqui
├── .claude/           ← Copie também
├── web/
│   ├── controllers/
│   ├── models/
│   └── views/
└── ...
```

Claude Code lê automaticamente quando você abre o projeto.

---

### .claude/skills/legacy-php-maintainer/SKILL.md

**O quê:** Skill de implementação segura  
**Como usar:**
```
/legacy-php-maintainer

[sua tarefa de desenvolvimento]
```

**O que faz:**
- Investiga padrões existentes
- Propõe mudanças seguras
- Avalia impacto
- Plano de rollback

**Exemplos inclusos:**
- Corrigir bug com segurança
- Adicionar campo novo
- Refatorar com compatibilidade

---

### .claude/skills/legacy-php-investigator/SKILL.md

**O quê:** Skill de mapeamento  
**Como usar:**
```
/legacy-php-investigator

[o que você precisa entender]
```

**O que faz:**
- Mapeia estrutura do projeto
- Detecta padrões de codificação
- Busca implementações similares
- Mapa de dependências

**Exemplos inclusos:**
- Investigar novo módulo
- Mapear dependências
- Encontrar padrões

---

## Arquivos de Suporte

### 📄 TROUBLESHOOTING.md

**Para:** Problemas específicos  
**Conteúdo:**
- Claude não segue CLAUDE.md
- Skill não aparece
- Claude refatora sem investigar
- Detecção de versão errada
- Database: Claude quer alterar schema
- E mais 20+ problemas

**Ação:** Se algo não funciona, procure aqui

---

### 📄 CONTRIBUTING.md

**Para:** Contribuir com melhorias  
**Conteúdo:**
- Como reportar bugs
- Como sugerir features
- Como adicionar exemplos
- Standards de código
- Processo de review
- Setup local
- Checklist

**Ação:** Se quer melhorar o projeto, comece aqui

---

### 📄 CHANGELOG.md

**Para:** Saber o que mudou  
**Conteúdo:**
- Versão atual (1.0.0)
- O que é novo
- Roadmap futuro
- Versioning policy
- Suporte por versão

**Ação:** Leia se atualizar ou entender história

---

### 📄 PROJECT_STRUCTURE.md

**Para:** Entender organização  
**Conteúdo:** Este arquivo  
**Ação:** Leia para navegar projeto

---

## Exemplos Organizados

### Em legacy-php-maintainer

```
.claude/skills/legacy-php-maintainer/examples/

├── exemplo_corrigir_bug.md
│   └── Cenário: Bug em função, como corrigir sem quebrar
│
├── [exemplo em desenvolvimento]
│   └── Mais casos reais serão adicionados
```

**Como cada exemplo é estruturado:**
1. Cenário (contexto real)
2. Prompt (o que você pergunta)
3. Resposta esperada (como Claude responde)
4. Resultado (o que você aprende)

---

### Em legacy-php-investigator

```
.claude/skills/legacy-php-investigator/examples/

├── exemplo_novo_modulo.md
│   └── Cenário: Implementar novo módulo copiando padrão
│
├── exemplo_dependencias.md
│   └── Cenário: Deletar função, mapear dependências antes
│
├── [exemplos em desenvolvimento]
│   └── Mais casos reais serão adicionados
```

---

## Como Adicionar Conteúdo

### Adicionar Novo Exemplo

1. **Escolha a Skill:**
   - Investigação → `.claude/skills/legacy-php-investigator/examples/`
   - Implementação → `.claude/skills/legacy-php-maintainer/examples/`

2. **Crie arquivo:**
   ```bash
   exemplo_seu_caso.md
   ```

3. **Use template:**
   ```markdown
   # Exemplo: [Seu Cenário]
   
   ## Cenário
   [Descrição]
   
   ## Como usar
   [Prompt]
   
   ## Resposta esperada
   [Output]
   
   ## Resultado
   [O que aprender]
   ```

4. **Submeta PR**

---

### Melhorar CLAUDE.md

Se encontrar regra que não funciona:

1. Teste em projeto real
2. Documente o problema
3. Abra Issue no GitHub
4. Contribua com melhoria

CLAUDE.md é "vivo" — evolui com feedback real.

---

### Traduzir para Outra Língua

```bash
legacy-php-maintainer/
├── README.md (português)
├── README.en.md (inglês)
├── README.es.md (espanhol)
├── CLAUDE.md (português)
├── CLAUDE.en.md (inglês)
```

Todos os arquivos markdown podem ser traduzidos.

---

## Fluxo de Contribuição

```
Seu problema
    ↓
Abre Issue GitHub
    ↓
Recebe feedback
    ↓
Você conserta localmente
    ↓
Submete PR
    ↓
Review do mantainer
    ↓
Merge
    ↓
Seu nome em CHANGELOG.md
```

---

## Integração com Seu Projeto

### Mínimo Necessário

Copie APENAS:
```
seu-projeto/
├── CLAUDE.md
└── .claude/skills/legacy-php-maintainer/SKILL.md
```

Funciona com o mínimo.

---

### Recomendado

Copie:
```
seu-projeto/
├── CLAUDE.md
├── .claude/skills/
│   ├── legacy-php-maintainer/SKILL.md
│   └── legacy-php-investigator/SKILL.md
├── QUICKSTART.md (opcional, para seu time)
└── TROUBLESHOOTING.md (opcional, para referência)
```

---

### Completo

Copie tudo e customize:
```
seu-projeto/
├── CLAUDE.md (customize com regras suas)
├── .claude/skills/ (ambas skills)
├── README.md → README.legacy-setup.md (renomeie)
├── QUICKSTART.md (customize com seu projeto)
└── TROUBLESHOOTING.md
```

---

## Versionamento

Legacy PHP Maintainer segue [Semantic Versioning](https://semver.org/):

```
versão: 1.0.0
        ↑ ↑ ↑
        │ │ └─ PATCH (bugfixes)
        │ └─── MINOR (features novas)
        └───── MAJOR (breaking changes)
```

---

## Suporte

**Perguntas sobre:**
- Como usar? → README.md ou QUICKSTART.md
- Problema específico? → TROUBLESHOOTING.md
- Como contribuir? → CONTRIBUTING.md
- O que mudou? → CHANGELOG.md

**Não achou?**
- Abra uma Issue no GitHub
- Escreva no Discussion

---

## Licença

Tudo sob **MIT License** — Livre para:
- ✅ Usar comercialmente
- ✅ Modificar
- ✅ Distribuir
- ✅ Usar privadamente

Obrigações:
- ⚠️ Incluir licença original
- ⚠️ Mencionar mudanças significativas

[Veja LICENSE para detalhes]

---

## Roadmap Visual

```
v1.0 (Agora)
├─ CLAUDE.md
├─ Skills básicas
└─ 3 exemplos

v1.1 (Próx.)
├─ Mais exemplos
├─ SVN guide
└─ Detecção ORM

v1.2 (Depois)
├─ Análise performance
├─ Detecção segurança
└─ Refactoring guide

v2.0 (Futuro)
├─ Integração com ferramentas
├─ Geração de testes
└─ Dashboard de debt técnica
```

---

## Tl;dr (Resumão)

| Arquivo | Leia se | Ação |
|---------|---------|------|
| README.md | Novo aqui | Entender tudo |
| QUICKSTART.md | Quer começar já | Copiar arquivos |
| CLAUDE.md | Tem projeto | Colocar na raiz |
| .claude/skills/* | Quer usar Skills | Copia para projeto |
| TROUBLESHOOTING.md | Algo deu errado | Procurar solução |
| CONTRIBUTING.md | Quer ajudar | Saiba como |
| CHANGELOG.md | Quer saber novidades | Leia history |

---

**Bem-vindo à arquitetura de Legacy PHP Maintainer!** 🎉

Qualquer dúvida, abra uma Issue.
