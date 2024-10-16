# Gym Flow API

**Gym Flow API** é uma aplicação desenvolvida para a gestão de academias, oferecendo recursos como controle de usuários, check-ins, monitoramento de planos de treino, gestão de assinaturas e muito mais. A aplicação é projetada para ser **escalável**, **segura** e **fácil de manter**, utilizando padrões modernos de arquitetura.

## Propósito

O principal objetivo da Gym Flow API é fornecer uma solução flexível e robusta para academias, permitindo integração com diferentes plataformas e serviços, além de ser modular e expansível para novas funcionalidades de forma eficiente.

## Arquitetura

A aplicação segue os princípios da **Clean Architecture** (Arquitetura Limpa) e o **Padrão Hexagonal** (também conhecido como **Ports and Adapters**). Esses padrões garantem uma separação clara entre as regras de negócio e os detalhes de implementação técnica, facilitando manutenção, testes e escalabilidade.

### Principais Conceitos

- **Clean Architecture**: Organiza a aplicação em camadas concêntricas, com dependências direcionadas do nível mais externo (infraestrutura e interfaces) para o mais interno (casos de uso e entidades). Isso permite que as regras de negócio (o núcleo da aplicação) sejam independentes de detalhes técnicos, como frameworks e bancos de dados.
  
- **Arquitetura Hexagonal (Ports and Adapters)**: Define "ports" (interfaces) que isolam o núcleo da aplicação dos "adapters" (implementações externas). Isso facilita a substituição de tecnologias (como serviços de e-mail ou bibliotecas de autenticação) sem alterar a lógica central.

- **Entidades Anêmicas (Interfaces)**: As entidades serão definidas como interfaces, focadas apenas em representar a estrutura de dados do sistema, mantendo as regras de negócio nos casos de uso. Isso segue uma abordagem de separação de responsabilidades.

## Estrutura de Pastas

A organização da aplicação segue uma estrutura modular e clara, respeitando os princípios mencionados:

```plaintext              
📦 root
┣ 📂 application
┃ ┣ 📂 entities                         # Definição das entidades (estruturas de dados)        
┃ ┣ 📂 use-cases                        # Casos de uso interfaces / implementação as regras de negócio
┃ ┣ 📂 errors                           # Definição de erros e exceções personalizados
┃ ┣ 📂 cryptography                     # Interfaces para funções de criptografia
┃ ┣ 📂 auth                             # Interfaces para autenticação
┃ ┣ 📂 repositories                     # Interfaces para acesso a dados (ex: Usuários, Roles)
┃ ┣ 📂 validators                       # Interfaces para Validações de dados
┃ 📂 infrastructure
┃ ┣ 📂 cryptography                     # Implementações de criptografia
┃ ┣ 📂 auth/                            # Implementações de autenticação e autorização
┃ ┣ 📂 repositories/                    # Implementações de repositórios para persistência de dados
┃ ┣ 📂 validators/                      # Implementações de de validadores
┃ 📂 presentation
┃ ┣ 📂 controllers/                     # Controladores que lidam com a entrada de dados externos e encaminha repostas com status http codes
┃ ┣ 📂 middlewares/                     # Middleware 
┃ 📂 main/                            
┃ ┣ 📂 config/                          # Configurações da aplicação (ex: variáveis de ambiente)
┃ ┣ 📂 adapters/                        # Adaptadores para integração com frameworks e ferramentas
┃ ┣ 📂 routes/                          # Definição de rotas HTTP da API
┃ ┣ 📂 factories/                       # Fábricas para instanciar casos de uso, controladores e dependências
┃ ┣ 📜server.ts
┃ 📂 tests/ 
```

### Camadas e suas Funções

- **Application**: Esta camada contém as regras de negócio e a lógica central da aplicação, organizadas em **casos de uso** e **entidades**. Interfaces para serviços externos, como criptografia, envio de e-mails, upload de arquivos e repositórios, também estão aqui, seguindo o princípio da inversão de dependências.
  
- **Infrastructure**: Implementa os adaptadores (adapters) para serviços externos. Por exemplo, o Bcrypt para hashing de senhas, o Nodemailer para envio de e-mails e o JWT para autenticação são todos implementados aqui.
  
- **Presentation**: Define os controladores e rotas da API, que interagem com os casos de uso e expõem a lógica de negócio via HTTP.

- **Main**: Contém as configurações da aplicação e a inicialização. As **factories** são responsáveis por criar e configurar as instâncias dos casos de uso, controladores e suas dependências.

## Escalabilidade

A arquitetura da Gym Flow API foi desenhada para ser altamente escalável e modular. A separação clara entre camadas permite que novos módulos e funcionalidades sejam adicionados com facilidade. Cada camada tem uma responsabilidade clara e bem definida, o que facilita a substituição de implementações ou a adição de novas tecnologias sem alterar a lógica principal.

Exemplos de escalabilidade:
- **Troca de Tecnologias**: Se precisar trocar o provedor de e-mails (de Nodemailer para AWS SES, por exemplo), basta substituir o adaptador na camada de **Infrastructure**.
- **Novas Funcionalidades**: A adição de novas funcionalidades, como a gestão de produtos, pode ser feita na camada de **Application**, sem impactar as outras partes da aplicação.

## Padrões e Princípios Utilizados

- **SOLID**: A aplicação adota os princípios SOLID, promovendo um design coeso, de fácil manutenção e altamente extensível.
- **Clean Code**: Priorizamos um código legível, organizado e simples de entender, facilitando a colaboração e evolução do projeto.
- **Separação de Responsabilidades**: Cada camada tem uma responsabilidade bem definida, promovendo a manutenção e testes mais simples e eficazes.
