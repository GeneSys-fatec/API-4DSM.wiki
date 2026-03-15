# 🔀 Fluxo de Desenvolvimento

Este documento define o padrão completo de trabalho com Git, incluindo nomenclatura de branches, commits, pull requests e fluxo de integração de código.

<br>

## 🌿 Estratégia de Branches
O projeto utiliza Git Flow com 3 branches principais:

| Branch | Descrição |
|------------|------------|
| **develop** | Branch principal de **desenvolvimento** → utilizada para integrar as funcionalidades concluídas pelas branches de tarefa. |
| **release** | Criada a partir da `develop` → utilizada para testes finais, correções de bugs e ajustes antes do merge na `master`. |
| **master** | Branch principal de **produção** → versão estável e pronta para uso do sistema. |

![Fluxograma do Processo de Desenvolvimento](https://github.com/user-attachments/assets/e475f495-9a3c-446d-a4f9-28e2e3cfd672)

<br>

## 1. Padrão de Nomenclatura de Branches

**Formato**:
```bash
GEN-[ID] 
```

**Componentes**:
- `GEN`: Prefixo padrão para identificação de tarefas.
- `[ID]`: Número identificador único da tarefa no Jira.

**Exemplo**:
```bash
GEN-001 
```

**Criação da Branch**:
```bash
# Criar a branch a partir da develop atualizada!
git checkout develop
git pull origin develop
git checkout -b GEN-001
```

<br>

## 2. Padrão de Commits
Commits devem ser frequentes e significativos. <br>
Mensagens de commits **claras** e no **imperativo** (tudo minúsculo).

| Tipo | Descrição | Exemplo |
|-----|-----------|--------|
| `<feat>` | Adição de uma **feature** (funcionalidade). | `feat: implementa cadastro de estações meteorológicas` |
| `<fix>` | Correção de um bug. | `fix: corrige erro na exibição de temperatura no dashboard` |
| `<docs>` | Atualização de documentação. | `docs: adiciona diagrama de modelo de BD para a aplicação` |
| `<style>` | Mudança de formatação, sem afetar o código. | `style: ajuste de nomes de variáveis para o padrão camelCase` |
| `<refactor>` | Refatoração do código, sem alterar funcionalidade. | `refactor: reorganiza estrutura das rotas de estações meteorológicas` |
| `<test>` | Adiciona ou modifica testes. | `test: adiciona testes unitários para validação de parâmetros meteorológicos` |
| `<chore>` | Atualizações menores que não impactam diretamente a funcionalidade do código. | `chore: atualização de dependências do projeto` |

**Exemplos de Commits**:
```bash
git commit -m "feat: implementa CRUD de estações"
git commit -m "test: implementa testes para autenticação JWT"
git commit -m "docs: atualiza documentação da API"
git commit -m "fix: corrige cálculo de alertas meteorológicos"
```

<br>

## 3. Pull Request (PR)

### Título da PR
```bash
GEN-[ID] descrição da implementação
```

**Exemplo**:
```bash
GEN-[ID] implementa CRUD de estações meteorológicas
```

### Template de PR
```bash
# [NOME_DA_TASK](LINK_DA_TASK_NO_JIRA)

# Contexto
Breve explicação sobre o que foi implementado ou corrigido.

# O que foi feito:
Lista objetiva das principais alterações realizadas no código.

# Como testar:
Descreve o passo a passo para validar a implementação.

# Casos específicos de teste:
Apresenta cenários adicionais ou situações especiais que devem ser testadas.
    
# Checklist 
Lista de verificação utilizada antes de aprovar o Pull Request.
```

**Exemplo**:
```bash
# [GEN-001](https://jira.com/browse/GEN-001)

# Contexto
Implementação da funcionalidade de geração de relatórios estatísticos com base nos dados meteorológicos coletados.

# O que foi feito:
- Criado endpoint `GET /api/relatorios/temperatura`.
- Implementado cálculo de média, mínima e máxima.
- Criado serviço para agregação de dados meteorológicos.
- Adicionado filtro por período.

# Como testar:
1. Inicie o servidor.
2. Acesse `GET /api/relatorios/temperatura?periodo=30dias`.
3. Verifique se os dados estatísticos são retornados.

# Casos específicos de teste:
- Período inválido: testar parâmetros incorretos.
- Sem dados no período: verificar resposta vazia.

# Checklist
- [ ] Código revisado
- [ ] Testes unitários criados
- [ ] Documentação atualizada
- [ ] Build passando no CI/CD
```

<br>

## 4. Fluxo Completo de Desenvolvimento 

### 1️⃣ Seleção da tarefa

1. O Desenvolvedor A seleciona uma tarefa no Jira.
2. O status da tarefa é alterado para _Em andamento_.
---

### 2️⃣ Criação da branch da tarefa

3. O desenvolvedor atualiza a branch de desenvolvimento:
```bash
git checkout develop
git pull origin develop
```

4. Cria a branch da tarefa seguindo o padrão:
```bash
git checkout -b GEN-[ID]
```

Exemplo:
```bash
git checkout -b GEN-001
```
---

### 3️⃣ Desenvolvimento da funcionalidade
5. O desenvolvedor implementa a funcionalidade ou correção.
6. Realiza **testes locais** para validar a implementação.
7. Realiza commits seguindo o padrão definido:

Exemplos:
```bash
git commit -m "feat: implementa CRUD de estações"
git commit -m "fix: corrige cálculo de alertas meteorológicos"
git commit -m "test: adiciona testes unitários para autenticação"
```

8. Envia a branch para o repositório no GitHub:
```bash
git push origin GEN-[ID]
```
---

### 4️⃣ Criação do Pull Request
9. O Desenvolvedor A cria um **Pull Request (PR) da branch da tarefa para a branch** `develop`.
10. O PR deve seguir o **template de Pull Request**, contendo:
- Contexto
- O que foi feito
- Como testar
- Casos específicos de teste
- Checklist
11. A tarefa no Jira é alterada para _Em revisão_.

---

### 5️⃣ Code Review
12. O Desenvolvedor B realiza o **code review** do Pull Request.

Possíveis resultados:

❌ **Reprovado**

13. O status da tarefa é alterado para _Reprovado_.
14. O Desenvolvedor A corrige os problemas apontados e atualiza o PR.

✅ **Aprovado**

15. O Desenvolvedor B realiza o **merge da branch da tarefa na** `develop`.
16. Após o merge, são realizados **testes adicionais na branch develop**.

---

### 6️⃣ Criação da Release

17. Um dos desenvolvedores (B, C ou D) cria um **Pull Request da** `develop` **para** `release`.

Objetivo da release:
- Realizar **testes finais**.
- Validar estabilidade da aplicação.
- Corrigir eventuais bugs antes da produção.

---

### 7️⃣ Homologação da Release
18. A equipe realiza **testes finais (homologação)** na branch **release**.

Possíveis resultados:

❌ **Reprovado**

19. A tarefa retorna para _Reprovado_.
20. O Desenvolvedor A realiza correções e reinicia o fluxo de revisão.

✅ **Aprovado**

21. O Pull Request recebe aprovação com a mensagem:
```bash
Aprovado! 👍
```

---

### 8️⃣ Deploy para produção
22. O Desenvolvedor A realiza o **merge da** `release` **para** `master`.

A branch master representa a versão estável de produção do sistema.

---

### 9️⃣ Conclusão da tarefa
23. Após o merge em produção, o Desenvolvedor A altera o status da tarefa no Jira para _Concluído_.
24. A funcionalidade passa a fazer parte da versão oficial do sistema.

---

### 📊 Resumo do Fluxo

1. Desenvolvedor pega tarefa no Jira;
2. Cria branch da tarefa a partir da develop;
3. Desenvolve e realiza commits;
4. Envia branch para o GitHub;
5. Cria PR para develop;
6. Code review (aprovação ou correção);
7. Merge na develop;
8. PR da develop para release;
9. Testes finais (homologação);
10. Merge da release para master;
11. Tarefa marcada como _Concluída_.

<img width="1063" height="617" alt="image" src="https://github.com/user-attachments/assets/dc763624-1351-477c-afd5-2e88376319a8" />

<br>

## 5. Boas Práticas

### Organização do Git
- ❌ Proibido push direto na master.
- Cada tarefa deve:
  - Ter uma branch própria.
  - Usar o ID da task do Jira no nome da branch.
- Pull Requests:
  - Devem ser revisados no mesmo dia útil.
- Commits:
  - Mensagens claras e padronizadas (feat:, fix:, docs:).
- 🔐 Segurança:
  - Proibido versionar ou compartilhar credenciais, chaves ou arquivos .env.

### Testes e Validação
- Nenhuma alteração pode:
  - Quebrar funcionalidades existentes.
- Validação obrigatória:
  - Back-end e front-end, garantindo integração correta.
- Quem causar falha:
  - Deve corrigir imediatamente para manter a estabilidade do sistema.
---

Este fluxo garante qualidade, rastreabilidade e colaboração eficiente entre todos os membros da equipe.