Welcome to the TechChallenge wiki!
Projeto separado em 4 módulos

1. Domain
Não possui dependência com nenhum projeto
Contém Entidades e Interfaces do Repositório
E Models/DTOs para troca de dados que serão usados na camada de API

2. Application
Depende somente do Domain
Possui as implementações dos UseCases e suas Interfaces
Interface de inicialização do repositório ( DatabaseInitializer) - na implementação SQL, usado para incializar o Migration

3. Infra
Data - Implementações do repositório banco de dados

4. API
Possui os Controllers da API e a injeção de dependência de serviços e de infra (Extensions/DependencyInjection) 
