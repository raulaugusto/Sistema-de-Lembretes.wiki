## Decisões de Projeto

1. **Escolha de Tecnologias**:
   - **Backend**: Utilizei Node.js com Express para criar uma API RESTful devido à sua simplicidade e popularidade para desenvolvimento rápido.
   - **Frontend**: React foi escolhido para criar uma interface interativa e modular. Utilizei `axios` para comunicação com a API.

2. **Estrutura do Projeto**:
   - **Backend**: A API foi estruturada com rotas separadas para criação, leitura e exclusão de lembretes. A lógica de manipulação de dados está dentro das rotas.
   - **Frontend**: O projeto foi dividido em componentes principais (`Header`, `Form`, `ReminderList`) para manter uma boa organização e reutilização de código.

3. **Validação e Erros**:
   - A validação de entradas foi realizada tanto no frontend quanto no backend para garantir que os dados enviados ao servidor estejam corretos.
   - Mensagens de erro claras foram implementadas para fornecer feedback ao usuário em caso de entradas inválidas.

4. **Estilização**:
   - Utilizei CSS básico e módulos SCSS para estilização dos componentes. O uso de módulos SCSS ajuda a evitar conflitos de CSS e mantém o código organizado.

5. **Armazenamento e Persistência**:
   - Para simplificar o projeto, os dados são armazenados apenas em memória no backend. Essa abordagem é adequada para um protótipo, mas para um projeto em produção, um banco de dados seria necessário.

# Instruções para Executar o Sistema

## Pré-requisitos

Certifique-se de que você tenha as seguintes ferramentas instaladas em seu ambiente de desenvolvimento:

- **Node.js** (versão 14 ou superior)
- **npm** (gerenciador de pacotes do Node.js)