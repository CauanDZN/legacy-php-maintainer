# Troubleshooting

Guia de resolução de problemas comuns ao usar Legacy PHP Maintainer.

## Claude não está seguindo as regras do CLAUDE.md

### Problema
Claude está refatorando código ou usando features modernas mesmo com CLAUDE.md

### Causa
- CLAUDE.md não foi detectado
- Claude foi iniciado antes de CLAUDE.md ser criado
- Claude Code cache não foi limpo

### Solução

1. **Verifique se CLAUDE.md existe**
   ```bash
   ls -la CLAUDE.md  # ou dir CLAUDE.md no Windows
   ```

2. **Reinicie Claude Code**
   - Feche completamente Claude Code
   - Abra novamente
   - CLAUDE.md será relido

3. **Se ainda não funcionar**
   - Copie conteúdo de CLAUDE.md
   - Cole no início do seu prompt
   - Use manualmente como contexto

## A Skill legacy-php-maintainer não aparece

### Problema
Ao digitar `/legacy-php-maintainer` Claude não reconhece

### Causa
- Arquivos da Skill estão em local errado
- Claude Code não recarregou skills

### Solução

1. **Verifique estrutura de pastas**
   ```
   .claude/
   └── skills/
       └── legacy-php-maintainer/
           └── SKILL.md  ← Deve existir este arquivo
   ```

2. **Reinicie Claude Code**
   - Feche e abra novamente

3. **Se ainda não aparece**
   - Verifique permissões da pasta
   - Tente criar skill manualmente via CLI Claude Code

## Claude está criando código sem investigar

### Problema
Claude gera código imediatamente sem análise

### Causa
- CLAUDE.md não está sendo respeitado
- Mensagem de prompt está muito diretiva
- Claude está em "modo rápido"

### Solução

1. **Use a Skill investigador primeiro**
   ```
   /legacy-php-investigator
   [sua pergunta]
   ```

2. **Seja explícito no prompt**
   ```
   ❌ Errado: "Adiciona cupom"
   ✅ Correto: "Antes de implementar cupom, investigue padrões similares"
   ```

3. **Se ainda não investigar**
   - Adicione ao prompt: "Sempre responda em 3 seções: Fluxo Atual, Arquivos Envolvidos, Implementação Proposta"

## Claude diz "não sei de onde você copiou"

### Problema
Claude nega que encontrou implementação similar

### Causa
- A busca de padrões não foi feita corretamente
- Padrão está em arquivo com nome diferente
- Padrão é muito diferente visualmente

### Solução

1. **Seja mais específico**
   ```
   ❌ "Procure padrões similares"
   ✅ "Procure funções com 'Desconto' no nome e mostre padrão de validação"
   ```

2. **Sugira onde procurar**
   ```
   "Desconto é implementado em DescontoController.php e Desconto.php.
    Mostre como copiar esse padrão para Cupom"
   ```

3. **Use a busca manual**
   ```bash
   grep -r "function.*Desconto" --include="*.php"
   grep -r "class.*Desconto" --include="*.php"
   ```

## Claude quer usar Trait/Interface

### Problema
Claude sugere criar Trait ou Interface

### Causa
- CLAUDE.md não está sendo respeitado
- Claude interpretou como "boa prática"

### Solução

1. **Rejeite a sugestão**
   ```
   "Não. Neste projeto PHP 5.6 não usamos Traits. 
    Mostre uma solução copiando padrão existente."
   ```

2. **Adicione ao contexto**
   ```
   "/legacy-php-maintainer
    
    Lembre: não crie Traits ou Interfaces sem solicitação explícita.
    Use sempre padrão duplicado se necessário."
   ```

## Claude quer fazer teste unitário

### Problema
Claude sugere criar teste para mudança

### Causa
- CLAUDE.md não proibiu explicitamente
- Claude interpretou como "boa prática"

### Solução

1. **Se seu projeto NÃO tem testes**
   ```
   "Este projeto não tem testes automatizados.
    Não crie testes. Valide manualmente."
   ```

2. **Se seu projeto TEM testes**
   ```
   "Não modifique código produtivo para passar em testes.
    Se o teste não passa, é o teste que está errado."
   ```

3. **Seja explícito no prompt**
   ```
   "Implemente sem testes. Validação manual somente."
   ```

## Claude detectou versão PHP errada

### Problema
Claude diz "PHP 8.0" quando é PHP 5.6

### Causa
- `composer.json` foi alterado mas servidor rodando versão velha
- Múltiplas versões instaladas
- composer.json informa versão incorreta

### Solução

1. **Diga a versão explicitamente**
   ```
   "Este projeto roda em PHP 5.6.
    Gere código compatível com PHP 5.6 APENAS.
    Sem arrow functions, typed properties, etc."
   ```

2. **Mostre código atual**
   ```php
   // Seu controller antigo como exemplo
   public function processar($id) {
       return $this->model->processar($id);
   }
   ```

3. **Peça confirmação**
   ```
   "Confirme: este código é PHP 5.6 compatível?"
   ```

## Projeto é MVC mas Claude não entende estrutura

### Problema
Claude coloca arquivos no lugar errado

### Causa
- Estrutura não é "padrão" (MVC puro)
- Nomes de diretórios não óbvios
- Falta documentação

### Solução

1. **Mostre estrutura real**
   ```
   .
   ├── web/
   │   ├── controllers/ → Controllers aqui
   │   ├── models/ → Models aqui
   │   └── views/ → Views aqui
   ├── database/ → Queries aqui
   └── lib/ → Funções gerais aqui
   ```

2. **Mostre exemplo existente**
   ```
   "Para adicionar novo controller, copie ProdutoController.php 
    em /web/controllers/ como modelo."
   ```

3. **Se muito customizado**
   ```
   "Use /legacy-php-investigator para mapear estrutura antes."
   ```

## Claude quer reescrever função velha

### Problema
Claude sugere reescrever função "legível"

### Causa
- Função é feia mas funciona
- Claude interpreta como "melhoria"

### Solução

1. **Seja claro sobre mudanças**
   ```
   ❌ "Melhore esta função"
   ✅ "Corrija o bug nesta função mantendo assinatura igual"
   ```

2. **Se quer melhoria**
   ```
   "OK reescrever, mas: 
    1. Assinatura igual (mesmos params, mesmo return)
    2. Comportamento idêntico
    3. Código de caller não muda"
   ```

3. **Sempre teste depois**
   - Teste função em todos os lugares que é usada
   - Verifique sem deixar erros

## Database: Claude quer alterar schema

### Problema
Claude sugere alterar tabelas para "otimizar"

### Causa
- Database é considerado "código"
- Claude interpreta como "melhoria"

### Solução

1. **Proteja o database**
   ```
   "Este projeto usa banco de dados em produção com dados antigos.
    Nunca proponha ALTER TABLE ou DROP sem autorização explícita.
    Quando necessário, sempre proponha migration com rollback."
   ```

2. **Se precisa alterar**
   ```
   "OK alterar tabela 'cupom':
    1. Mostre SQL de ALTER TABLE
    2. Mostre SQL de ROLLBACK
    3. Mostre índices necessários"
   ```

## Claude não encontra código ao fazer grep

### Problema
Claude diz "não encontrei nada" mas código existe

### Causa
- Padrão de busca está fraco
- Arquivo está em lugar inesperado
- Extensão diferente (.php vs .inc)

### Solução

1. **Tente você mesmo**
   ```bash
   grep -r "palavra-chave" --include="*.php" --include="*.inc"
   ```

2. **Mostre o resultado para Claude**
   ```
   "Encontrei em arquivo X linha Y. Mostre padrão."
   ```

3. **Se muitos resultados**
   ```
   "grep retornou 50 resultados. Procure especificamente 
    por padrão de função/classe, não string literal."
   ```

## Posso misturar PHP 5.6 e 7.4?

### Pergunta
Projeto tem arquivos mistos de versão

### Resposta

**Sim, mas:**

1. **Detecte por arquivo**
   ```
   "Este arquivo usa namespaces (PHP 5.3+)
    Este usa apenas functions globais (PHP 4)
    Adapte compatibilidade por arquivo."
   ```

2. **Use maior compatibilidade**
   ```
   "Assuma PHP 5.6 como piso.
    Se arquivo específico permite 7.x, ok, mas marque com comentário."
   ```

3. **Melhor ainda**
   ```
   "Qual é a versão PHP MÍNIMA do servidor?
    Gere código para essa versão."
   ```

## Mais dúvidas?

### Abra uma Issue

```bash
# No GitHub
Título: "Troubleshooting: [seu problema]"
Descrição:
- PHP version
- Projeto estrutura (MVC/outro)
- O que você pediu para Claude
- O que Claude fez
- O que deveria ter feito
```

### Contribua com sua solução

Encontrou uma solução para um problema? Abra um PR atualizando este arquivo!

---

**Bem-vindo à comunidade de legado PHP! 🔧**
