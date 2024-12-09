
# Relatório de Qualidade

## Introdução

O ZLO TPA foi desenvolvido com o intuito de possuir qualidade de código, segurança e manutenibilidade. Para isso, foram utilizados métodos e ferramentas de validação, como o SonarQube, e práticas modernas de desenvolvimento, garantindo que o fluxo percorrido nele seja eficiente, seguro e escalável.

Este relatório apresenta evidências da qualidade do código, incluindo métricas de bugs, vulnerabilidades, cobertura de testes e exemplos de boas práticas.

---

## Métricas de Qualidade (SonarQube)

O SonarQube foi utilizado para avaliar a qualidade do código em vários aspectos:

### 1. **Quality Gate Status**
- **Indicador**: [![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Davi-PF_frontendtcc&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Davi-PF_frontendtcc)
- **Descrição**: O projeto cumpre os requisitos mínimos de qualidade, com nenhum problema crítico pendente.

### 2. **Avaliação de Segurança**
- **Indicador**: [![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=Davi-PF_frontendtcc&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=Davi-PF_frontendtcc)
- **Descrição**: O código está classificado como altamente seguro, sem vulnerabilidades conhecidas.

### 3. **Vulnerabilidades**
- **Indicador**: [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=Davi-PF_frontendtcc&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=Davi-PF_frontendtcc)
- **Descrição**: Não foram detectadas vulnerabilidades no projeto.

### 4. **Manutenibilidade**
- **Indicador**: [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=Davi-PF_frontendtcc&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=Davi-PF_frontendtcc)
- **Descrição**: O projeto apresenta um código de fácil manutenção, com baixa complexidade e alto índice de reaproveitamento.

### 5. **Bugs**
- **Indicador de Bugs**: [![Bugs](https://sonarcloud.io/api/project_badges/measure?project=Davi-PF_frontendtcc&metric=bugs)](https://sonarcloud.io/summary/new_code?id=Davi-PF_frontendtcc)
- **Descrição**: Foram corrigidos todos os bugs detectados, garantindo alta confiabilidade.

---

## Cobertura de Testes

### 1. **Relatório de Cobertura**
- **Indicador**: Utilizado Jest para code coverage juntamente do Codecov para visualização.
- **Objetivo**: Garantir que tudo esteja devidamente testados.

Evidência:
![image](https://github.com/user-attachments/assets/0164e5a3-4b70-45f8-b6d4-fab30b38e690)

---

## Organização Modular

A estrutura do projeto segue o princípio da modularidade, com responsabilidades bem definidas:

- **`src/components`**:
  - Componentes reutilizáveis como `Button`, `Input`, e `LoadingScreen`.
  - `styles`: Subpastas específicas para estilos de componentes.

- **`src/pages`**:
  - Cada página possui seus próprios hooks, helpers e estilos, isolando a lógica e aparência.

- **`src/functions`**:
  - **`dataRelated`**: Funções específicas para manipulação de dados (`useDecryptData`, `useFetchData`).
  - **`generalFunctions`**: Utilitários genéricos reutilizáveis.

- **`src/constants`**:
  - Armazena valores constantes, evitando hardcoding e melhorando a manutenção.

- **`src/routes`**:
  - Configuração e definição de rotas para a aplicação.

- **`src/utils`**:
  - Funções auxiliares que não pertencem a um domínio específico.

### 1. Princípios de Código Limpo

- **Responsabilidade única**:
  - Cada módulo, componente ou função tem uma responsabilidade única e bem definida.

- **Nomeação clara**:
  - Nomes autoexplicativos para arquivos, pastas, funções e variáveis.

- **Reutilização**:
  - Componentes e funções reutilizáveis são organizados para evitar duplicação de código.

### 2. Comentários e Documentação

- **Documentação em hooks e funções críticas**:
  - Cada hook ou função que realiza operações complexas é acompanhado de comentários claros.

- **Estilo uniforme**:
  - Seguir um padrão consistente de comentários (ex.: `//` para explicações rápidas e `/** */` para documentar funções).

---

### 3. Estilo de Código

- **Estilos centralizados**:
  - Utilizar o diretório `styles` para arquivos globais e pastas `styles` em componentes e páginas para estilos locais.

- **Padronização de código**:
  - Uso de um linter (como ESLint) e formatação consistente com ferramentas como Prettier.

---

### 4. Boas Práticas de Desenvolvimento

- **Separação de responsabilidades**:
  - **Componentes**: Elementos visuais.
  - **Hooks**: Lógica reutilizável.
  - **Helpers**: Funções auxiliares específicas.

- **Divisão lógica nas páginas**:
  - Cada página está organizada para incluir somente o necessário (hooks, helpers, estilos).

---

## Evidências do SonarQube

1. **Capturas de Tela do SonarQube**:

   - Visão geral da confiabilidade:

![image](https://github.com/user-attachments/assets/28a88575-c85e-4c72-9400-dd8ee132a638)

   - Visão geral de segurança:

![image](https://github.com/user-attachments/assets/d2377a58-0e13-4401-9c03-7ed2c03eabef)

   - Visão geral da manutenibilidade

![image](https://github.com/user-attachments/assets/40c5c5f1-a1c6-4946-ac30-cd59bcfdf634)

   - Issues

![image](https://github.com/user-attachments/assets/7d528396-2214-4710-97f7-aea03042c7d7)

2. **Relatórios de Cobertura de Testes**:

![image](https://github.com/user-attachments/assets/8f75f683-be23-463f-a2eb-3ce9c240a92e)
![image](https://github.com/user-attachments/assets/32c7e8e2-48ca-4b69-a075-55ef199956b5)

![image](https://github.com/user-attachments/assets/353e6e83-0d4b-4388-9aac-5334c4424a28)

![image](https://github.com/user-attachments/assets/9e6828ee-aecc-41d0-a699-c504edeb56b0)




---

## Conclusão

O ZLO TPA não só atende aos requisitos funcionais da aplicação como também se destaca pela qualidade técnica, segurança e manutenibilidade. A utilização de ferramentas como SonarQube e o Codecov, além da aplicação de boas práticas de desenvolvimento garantem que este módulo esteja pronto para evoluir conforme a plataforma ZLO cresce.
