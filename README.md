# Cerâmica Friburgo · Catálogo e orçamentos

**React · JavaScript · Vite · CSS**

Quem vai construir pode calcular a quantidade de peças por metro quadrado, comparar as medidas dos produtos e pedir um orçamento pelo WhatsApp. A equipe da cerâmica mantém o catálogo atualizado pelo painel administrativo.

[API em Java e Spring Boot](https://github.com/JoaoKDS/ceramica-friburgo-backend) · [Execução local](#execução-local) · [Organização do código](#organização-do-código)

## Conheça a aplicação

| 1 · Página inicial | 2 · Catálogo |
| :--- | :--- |
| [![Página inicial com a apresentação da Cerâmica Friburgo e o botão Ver catálogo](docs/imagens/inicio.webp)](docs/imagens/inicio.webp) | [![Busca por produto, filtros por categoria, calculadora e controles de quantidade](docs/imagens/catalogo.webp)](docs/imagens/catalogo.webp) |
| **3 · Pedido de orçamento** | **4 · Painel administrativo** |
| [![Lista de itens com quantidades, dados para retirada e botão de envio pelo WhatsApp](docs/imagens/orcamento.webp)](docs/imagens/orcamento.webp) | [![Painel com busca, cadastro, edição e remoção de produtos](docs/imagens/painel.webp)](docs/imagens/painel.webp) |

Clique nas imagens para ampliar.

## Do catálogo ao WhatsApp

1. **Encontrar o material.** O cliente pesquisa por nome ou medida e filtra o catálogo por categoria, como blocos cerâmicos, blocos estruturais, lajotas e canaletas.
2. **Estimar a quantidade.** A calculadora por m² ajuda a dimensionar a compra. O cliente pode ajustar as quantidades antes de incluir os itens no orçamento.
3. **Revisar o pedido.** A seleção fica salva no navegador. O cliente pode voltar depois, remover itens e conferir os avisos sobre entrega e grandes quantidades.
4. **Pedir a cotação.** O site organiza os produtos, as quantidades e as informações de entrega ou retirada em uma mensagem. O cliente revisa e envia pelo WhatsApp.

A API fornece os dados dos produtos. O orçamento fica no navegador e a conversa com a cerâmica acontece pelo WhatsApp.

## Organização do código

| Arquivo | Responsabilidade |
| --- | --- |
| [App.jsx](src/App.jsx) | Alterna entre o site e o painel pela rota `/#/admin`. O React carrega o código do painel sob demanda com `lazy` e `Suspense`. |
| [Catalogo.jsx](src/components/Catalogo.jsx) | Exibe os produtos e os controles de seleção. |
| [CalculadoraM2.jsx](src/components/CalculadoraM2.jsx) | Estima a quantidade de peças pela área informada. |
| [useProdutos.js](src/hooks/useProdutos.js) | Carrega os dados do catálogo. |
| [useCarrinho.js](src/hooks/useCarrinho.js) | Gerencia os itens do orçamento e suas quantidades. |
| [PainelOrcamento.jsx](src/components/PainelOrcamento.jsx) | Reúne os itens e os campos para a solicitação pelo WhatsApp. |
| [admin](src/admin) | Contém as telas e a comunicação com a API para gerenciar produtos. |

## Execução local

Use Git, Node.js e npm. Para carregar o catálogo e usar o painel, siga as [instruções do back-end](https://github.com/JoaoKDS/ceramica-friburgo-backend#execução-local). Com o servidor iniciado, confira se [GET /produtos](http://localhost:8080/produtos) retorna uma lista em JSON.

Em outro terminal, baixe o front-end e instale as dependências a partir do arquivo de lock.

```powershell
git clone https://github.com/JoaoKDS/ceramica-friburgo-frontend.git
Set-Location ceramica-friburgo-frontend
npm ci
npm run dev
```

| Acesso local | Endereço |
| --- | --- |
| Site | [http://localhost:5173/](http://localhost:5173/) |
| Catálogo | [http://localhost:5173/#catalogo](http://localhost:5173/#catalogo) |
| Painel administrativo | [http://localhost:5173/#/admin](http://localhost:5173/#/admin) |

Use no painel as credenciais administrativas configuradas no back-end. Mantenha as senhas do painel e do PostgreSQL fora do código e das variáveis públicas do front-end.

### Se o site abrir sem produtos

- **A API retorna uma lista vazia (`[]`).** Cadastre um produto de teste pelo painel no ambiente local e recarregue o catálogo.
- **A API retorna produtos, mas o site exibe um erro.** Na aba de rede do navegador, confira a URL da requisição a `/produtos`. Em desenvolvimento, a API local responde na porta 8080. Se o Vite usar outra porta além de 5173, confira se a origem exibida no terminal está autorizada em `CORS_ORIGINS` no back-end.
- **A API não responde.** Confira se o PostgreSQL está ativo e se o terminal do back-end mostra `Started BackendApplication`.
