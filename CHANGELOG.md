# Changelog

Histórico de versões do Legacy PHP Maintainer.

## [1.0.0] — 2026-06-08

### 🎉 Lançamento Inicial

Primeira versão pública com suporte completo para sistemas PHP legados.

#### ✨ Features

- **CLAUDE.md** — Configuração automática para Claude Code
  - Detecção automática de versão PHP (5.6+)
  - Regras de compatibilidade
  - Investigação obrigatória antes de código
  - Estrutura de resposta padronizada

- **Skill: legacy-php-maintainer**
  - Implementação segura de mudanças
  - Análise de impacto
  - Plano de rollback
  - Preservação de compatibilidade

- **Skill: legacy-php-investigator**
  - Mapeamento de estrutura
  - Detecção de padrões
  - Busca de dependências
  - Relatório de impacto

#### 📚 Documentação

- README.md — Guia completo
- QUICKSTART.md — Começar em 5 minutos
- TROUBLESHOOTING.md — Problemas comuns
- CONTRIBUTING.md — Como contribuir
- CHANGELOG.md — Este arquivo
- Exemplos em cada Skill

#### 📝 Exemplos Inclusos

- `exemplo_corrigir_bug.md` — Corrigir bug com segurança
- `exemplo_novo_modulo.md` — Implementar novo módulo
- `exemplo_dependencias.md` — Mapear dependências

#### 🎯 Targets Suportados

- PHP 5.6 — Full support
- PHP 7.0–7.4 — Full support with cautions
- PHP 8.0+ — Full support
- MySQL/MariaDB — Queries adapted
- PostgreSQL — Queries adapted
- SVN/Git — VCS agnostic

### 🔧 Technical Details

- Language: Markdown + SKILL format
- Size: ~50KB without examples
- Dependencies: Claude Code only
- Compatibility: Windows, macOS, Linux

---

## Roadmap

### v1.1 (Planejado)

- [ ] Mais exemplos de casos reais
- [ ] Integração com SVN específica
- [ ] Detecção de ORM (Doctrine, etc)
- [ ] Padrão de resposta para migrations
- [ ] Guia de legacy code smells

### v1.2 (Planejado)

- [ ] Suporte para PHP 4.x (se houver demanda)
- [ ] Análise de performance
- [ ] Detecção de segurança (XSS, SQL injection)
- [ ] Recomendações de refactoring gradual

### v2.0 (Futuro)

- [ ] Integração com ferramentas de análise estática
- [ ] Geração automática de testes
- [ ] Dashboard de "debt" técnica
- [ ] Automação de refactoring seguro

---

## Contribuidores

Obrigado pelos issues, PRs e feedback!

- **Criador**: [Seu Nome]
- **Comunidade**: Issues e contribuições recebidas com carinho

Veja CONTRIBUTING.md para adicionar seu nome aqui.

---

## Versioning

Seguimos [Semantic Versioning](https://semver.org/):

- **MAJOR** — Mudança incompatível (CLAUDE.md quebra)
- **MINOR** — Features novas (nova Skill)
- **PATCH** — Bugfixes (correção em resposta)

---

## Suporte por Versão

| Versão | Status | Suporte até |
|--------|--------|------------|
| 1.0.x  | ✅ Atual | Indefinido |
| 0.9.x  | ⚠️ Depreciado | 2026-12-08 |
| < 0.9  | ❌ EOL | N/A |

---

## Como Reportar Issues

1. Abra uma Issue no GitHub
2. Inclua: PHP version, estrutura, prompt, resposta esperada
3. Label: bug, enhancement, question, documentation
4. Descreva passo-a-passo para reproduzir

---

## Como Sugerir Features

1. Abra uma Discussion no GitHub
2. Descreva o caso de uso
3. Mostre exemplo de como deveria funcionar
4. Explique por que é importante para legado PHP

---

## Licença

MIT — Livre para uso comercial e pessoal

---

## Reconhecimentos

Construído para a comunidade de mantenedores de sistemas legados, com experiência real de:

- Sistemas ERP em PHP 5.6
- Aplicações educacionais
- Integrações de terceiros antigas
- Códigos sem testes
- Bases com dívida técnica

Se você mantém código legado, este projeto é para você. ❤️

---

Última atualização: 2026-06-08
