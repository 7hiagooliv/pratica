## 📝 Fundamentos do AWS CloudFormation

### 1. Benefícios do AWS CloudFormation e formatos para criação de modelos
*   **Infraestrutura como Código (IaC):** Permite tratar a infraestrutura da mesma forma que tratamos o código de uma aplicação, aplicando versionamento (Git), revisões de código e automação.
*   **Consistência e Repetibilidade:** Garante que o ambiente de Desenvolvimento, Homologação e Produção sejam criados exatamente iguais, eliminando erros humanos de configuração manual.
*   **Formatos Suportados:**
    *   **YAML:** Formato mais legível e limpo, amplamente utilizado por permitir comentários integrados no código e uma sintaxe baseada em indentação.
    *   **JSON:** Formato estruturado baseado em chaves e valores, ideal para integrações automatizadas entre sistemas e APIs, embora seja mais verboso para escrita manual.

### 2. Acessando o AWS CloudFormation para criar uma Stack
*   **O que é uma Stack (Pilha):** É a unidade básica de gerenciamento no CloudFormation. Quando você faz o upload de um modelo (template), todos os recursos definidos nele (VPCs, Instâncias, Bancos de Dados) são criados, atualizados ou excluídos juntos como uma única Stack.
*   **Formas de Acesso:** Os modelos podem ser aplicados via **Console Web da AWS** (fazendo o upload do arquivo ou apontando para um bucket S3) ou via **AWS CLI** através do terminal.

### 3. Diferença entre AWS CloudFormation e Terraform
Embora ambas sejam ferramentas líderes em Infraestrutura como Código (IaC), elas possuem propostas diferentes:

| Característica | AWS CloudFormation | Terraform |
| :--- | :--- | :--- |
| **Escopo** | Exclusivo e nativo para a AWS. | Multicloud (AWS, Azure, GCP, On-Premises, etc.). |
| **Gerenciamento de Estado** | O estado da infraestrutura é gerenciado automaticamente pela AWS em segundo plano. | O estado é salvo em um arquivo local ou remoto (`.tfstate`) que precisa ser gerenciado pelo usuário. |
| **Sintaxe** | Utiliza arquivos declarativos padrões de mercado: **YAML** ou **JSON**. | Utiliza uma linguagem declarativa própria da HashiCorp chamada **HCL** (HashiCorp Configuration Language). |
| **Suporte a novos recursos** | Geralmente recebe suporte imediato no "Dia Zero" para novos lançamentos de serviços da AWS. | Depende da atualização do provedor (provider) da AWS mantido pela comunidade e pela HashiCorp. |
