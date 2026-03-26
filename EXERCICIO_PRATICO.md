# ESPECIFICAÇÃO DE REQUISITOS - TICKET-842: Catálogo de Produtos TechStore

**Status:** A Fazer  
**Atribuição:** [Equipe de Desenvolvimento Web]  
**Projeto:** TechStore - Plataforma E-commerce (Novo Projeto MVC)

---

## 1. Visão Geral do Projeto

Iniciamos a construção do módulo de catálogo de produtos da TechStore a partir de um pacote ASP.NET Core MVC em branco. A principal diretriz arquitetural estipulada para a interface de usuário é a modularização preventiva das *Views*. Assim sendo, as frentes de apresentação de entidades (objetos) devem ser concebidas mediante o isolamento em *Partial Views* próprias. 

O entregável desta Sprint compreende a especificação da estrutura de Produto, elaboração de sua listagem em memória na Controller, e elaboração da arquitetura limpa de Views em formato de "Cartões" (Cards) individuais de produtos.

**Restrições de Escopo:** O escopo inicial lida com a mecânica interna do MVC (C# / Razor). O uso de chamadas assíncronas no cliente (AJAX/Fetch API) ou dependência deliberada de bibliotecas CSS como Bootstrap/Tailwind **não devem** integrar este fluxo (podem ser aplicados estilos inline simples ou HTML bruto). 

---

## 2. Requisitos Técnicos e Fluxo de Tarefas

### Tarefa 1: Modelagem Estrutural (`Models/`)
- Elaborar a classe `Product.cs`.
- A assinatura da entidade exige os parâmetros mínimos a seguir:
  - `Id` (numérico)
  - `Name` (texto)
  - `Description` (texto)
  - `Price` (decimal)

### Tarefa 2: Definição do Controlador (`Controllers/HomeController.cs`)
- Implementar as rotinas mínimas na action padrão `Index()`.
- Provisionar uma lista simulada (Mock) em memória de tipo genérico contendo instâncias do recém-criado `Product`.
- Submeter e repassar a coleção instanciada via argumento da rotina padrão de retorno `View([colecao])`.

### Tarefa 3: Componentização (Partial View - `Views/Home/`)
- Criar novo template `_ProductCard.cshtml`.
- Exigência imperativa de vinculação de tipo: `@model [NamespaceProjeto].Models.Product`. **Nota:** Não vincular a coleções (listas), mas estritamente a um objeto único.
- Propor demarcação HTML bruta simples, empacotando os atributos do produto (ex: uma `<div>` envolvendo Nome, Preço e Descrição).

### Tarefa 4: Acoplamento na Página Mestre (`Views/Home/Index.cshtml`)
- Vincular a lista tipada recebida do controlador como modelo da página `Index.cshtml`.
- Implantar laço condicional interativo de percurso (`foreach`) iterando o modelo suprido.
- A cada iteração efetuada pelo controlador de laço, o componente filho deverá ser processado e injetado localmente via instrução equivalente a: `@await Html.PartialAsync("_ProductCard", [objeto_corrente])`.

---

**Nota para Autores de PR e Revisores Técnicos:**
As avaliações de código rejeitarão de imediato implementações (Merge Requests) que inserirem tags HTML de especificidade física do Produto atreladas aos blocos da View principal. Reforça-se que toda renderização referente a instâncias únicas de "Produto" deve residir em sua Partial View isolada.
