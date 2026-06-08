# Contribuindo para Legacy PHP Maintainer

Obrigado por considerar contribuir! Este guia explica como adicionar à coleção de Skills e exemplos.

## Como Contribuir

### 1. Reportar Bugs

Encontrou um problema? Abra uma Issue com:

- **Título claro**: "Skill legend-php-maintainer não detecta PHP 5.6"
- **Descrição**: O que aconteceu vs o que deveria acontecer
- **PHP Version**: Qual versão você testa
- **Exemplo mínimo**: Código que reproduz o problema

### 2. Sugerir Melhorias

Tem uma ideia? Abra uma Issue com label `enhancement`:

- **Título**: Breve descrição da melhoria
- **Motivação**: Por que isso seria útil?
- **Exemplo**: Como seria usado?

### 3. Adicionar Exemplos Novos

Resolveu um problema comum? Adicione um exemplo!

**Passo 1: Crie o arquivo**

```bash
.claude/skills/legacy-php-maintainer/examples/exemplo_seu_caso.md
```

**Passo 2: Use este template**

```markdown
# Exemplo: [Seu Cenário]

## Cenário
[Descrição do problema]

## Como usar a Skill
[Prompt que você daria]

## Resposta Esperada
[O que o Claude deveria responder]

## Resultado
[Screenshot ou código final]
```

**Passo 3: Submeta um PR**

### 4. Melhorar Skills Existentes

Se tem sugestões para `legacy-php-maintainer` ou `legacy-php-investigator`:

1. Fork o repositório
2. Edite `.claude/skills/[skill-name]/SKILL.md`
3. Teste com um projeto real
4. Abra um PR com explicação das mudanças

### 5. Traduzir

Quer disponibilizar em outra língua?

```
legacy-php-maintainer/
├── README.md (português)
├── README.en.md (inglês)
├── CONTRIBUTING.md (português)
└── CONTRIBUTING.en.md (inglês)
```

Translate:
- README.md
- CLAUDE.md
- SKILL.md (ambas skills)
- Exemplos

Abra um PR com os arquivos traduzidos.

## Standards de Contribuição

### Para Skills (.claude/skills/*/SKILL.md)

- ✅ **Início claro**: Nome e descrição óbvios
- ✅ **Quando usar**: Deixe claro quando aplicar
- ✅ **Exemplos**: Mínimo 2 exemplos de uso
- ✅ **Limitações**: Be honest sobre o que não faz
- ✅ **Formato**: Use template padrão

### Para Exemplos (.claude/skills/*/examples/*.md)

- ✅ **Título descritivo**: Não seja vago
- ✅ **Cenário realista**: Use casos verdadeiros
- ✅ **Prompt específico**: Mostre exatamente o que digitar
- ✅ **Resposta estruturada**: Mostre formato esperado
- ✅ **Lesson learned**: O que aprender disso

### Para CLAUDE.md

- ✅ **Claro**: Sem jargão desnecessário
- ✅ **Prático**: Regras que realmente funcionam
- ✅ **Testado**: Já foi usado em projeto real
- ✅ **Compatível**: Não quebra PHP 5.6

## Processo de Review

1. **Você submete PR**
2. **Maintainers fazem review**
   - Análise técnica
   - Compatibilidade
   - Qualidade de escrita
3. **Você ajusta se necessário**
4. **PR é merged**
5. **Seu nome vai no CHANGELOG.md**

## Código de Conduta

- ✅ Seja respeitoso
- ✅ Critique ideias, não pessoas
- ✅ Aceite feedback construtivo
- ✅ Ajude outros contribuidores

## Testes

Antes de submeter:

1. **Teste sua Skill/Exemplo**
   - Use com um projeto real
   - Verifique resposta esperada

2. **Verifique Compatibilidade**
   - Se é PHP-related: teste em PHP 5.6 se possível
   - Se é estrutura: teste em diferentes diretórios

3. **Revise Escrita**
   - Markdown válido
   - Sem typos
   - Exemplos de código formatados corretamente

## Setup Local

```bash
# Clone
git clone https://github.com/seu-usuario/legacy-php-maintainer.git
cd legacy-php-maintainer

# Crie uma branch
git checkout -b meu-exemplo

# Faça mudanças
# Teste localmente com Claude Code

# Commit
git commit -m "Add exemplo: [descrição]"

# Push
git push origin meu-exemplo

# Abra PR no GitHub
```

## Estrutura de Commits

```
type(scope): subject

body
```

**Types:**
- `feat` — Nova skill ou exemplo
- `fix` — Bug em skill existente
- `docs` — Documentação
- `refactor` — Reorganização sem mudança

**Scope:**
- `maintainer-skill`
- `investigator-skill`
- `claude-config`
- `examples`
- `docs`

**Exemplos:**

```
feat(examples): add exemplo de refactoring com segurança

docs(readme): clarify PHP 5.6 compatibility

fix(maintainer-skill): detect PHP version from ini_get instead of composer.json
```

## Checklist antes de Submeter

- [ ] Testei com Claude Code em projeto real
- [ ] Código/exemplo segue os padrões do projeto
- [ ] Markdown está válido
- [ ] Sem typos ou erros de sintaxe
- [ ] Compatível com PHP 5.6+
- [ ] Documentação está clara
- [ ] Exemplos de código funcionam

## Dúvidas?

Abra uma Issue com label `question` ou venha conversar nas Discussions!

---

**Obrigado por fazer Legacy PHP Maintainer melhor! 🙏**
