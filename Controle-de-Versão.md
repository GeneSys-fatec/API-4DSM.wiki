# 🧬 Controle de Versão

Este projeto utiliza **Semantic Versioning** para organizar e comunicar as mudanças entre versões do sistema. <br>
O versionamento segue o padrão `x.y.z`, permitindo identificar rapidamente o impacto de cada atualização no sistema.

<br>

## 📦 Formato da Versão
O número da versão segue a estrutura:
```bash
x.y.z
```

Onde:
### x — Major (Principal)
Indica **mudanças estruturais significativas** que podem quebrar compatibilidade com versões anteriores.

Exemplos:
- Mudança na arquitetura do sistema.
- Alteração na estrutura da API.
- Alteração do modelo de dados do banco.
- Mudanças no formato dos dados enviados pelas estações meteorológicas.

Exemplo de incremento:
```bash
1.4.2 → 2.0.0
```

---

### y — Minor (Funcionalidades)
Indica **adição de novas funcionalidades ou melhorias** que mantêm compatibilidade com versões anteriores.

Exemplos:
- Implementação de novos dashboards meteorológicos.
- Adição de novos parâmetros climáticos.
- Implementação de novos relatórios estatísticos.
- Inclusão de novas visualizações no mapa de estações.

Exemplo de incremento:
```bash
1.4.2 → 1.5.0
```

---

### z — Patch (Correções)
Indica **correções menores**, sem alteração de funcionalidades.

Exemplos:
- Correção de cálculo de alertas meteorológicos.
- Ajuste na conversão de unidades de temperatura.
- Correção de bugs na API.
- Ajustes de segurança ou documentação.

Exemplo de incremento:

```bash
1.4.2 → 1.4.3
```

---

<br>

## 📜 Regras de Incremento

O versionamento segue as seguintes regras:

- Quando a versão Major é incrementada, Minor e Patch voltam para 0
```bash
1.5.3 → 2.0.0
```

- Quando a versão Minor é incrementada, Patch volta para 0
```bash
1.5.3 → 1.6.0
```

- O número da versão sempre cresce numericamente
```bash
1.8.0 → 1.9.0 → 1.10.0
```

<br>

## ⚖️ Política de Releases
O projeto segue a seguinte política de lançamento:

Versão | Descrição
-- | --
0.x.x | Versões iniciais de desenvolvimento
1.0.0 | Primeira versão estável do sistema
x.y.z | Evolução contínua seguindo Semantic Versioning

<br>

## 🏷️ Identificação das Versões

Cada versão do sistema será identificada utilizando:

### Tags Git

Versões marcadas no repositório:
```bash
v1.0.0
v1.1.0
v1.2.0
v1.2.1
```
Essas tags são criadas no GitHub.

### Releases

Cada versão possui uma Release contendo:
- Descrição das mudanças.
- Novas funcionalidades.
- Melhorias implementadas.
- Correções de bugs.

<br>

## 📝 Exemplo de Release Notes
```bash
Release v1.3.0
```

**Novas Funcionalidades**
- Implementação de dashboards com dados meteorológicos.
- Adição de visualização de estações em mapa.
- Inclusão de geração automática de alertas climáticos.

**Melhorias**
- Otimização de consultas no banco de dados.
- Melhoria na exibição de gráficos no dashboard.

**Correções**
- Corrigido erro na conversão de unidades de temperatura.
- Ajustado cálculo de alertas meteorológicos.

---

Esta estrutura garante que qualquer pessoa do time ou colaborador externo entenda rapidamente o impacto de uma atualização apenas observando o número da versão.