# Dashboard de Rastreabilidade de Compras – DOMUS Construções Modulares

Sistema web **offline** para acompanhar todo o ciclo de compras de uma empresa de construção modular: solicitação, cotação, aprovação, compra e recebimento.

Projeto de conclusão de curso (TCC) do SENAI.

## O problema

A DOMUS, empresa de chalés modulares em Minas Gerais, passou a ter várias obras simultâneas. Com isso, aumentou o volume de máquinas, ferramentas e materiais a comprar, e o controle por papéis e anotações soltas deixou de funcionar. Faltava uma visão única do que foi pedido, em que etapa está, quanto foi aprovado e quando a entrega está prevista.

## A solução

Um dashboard que roda direto no navegador, sem servidor e sem internet, reunindo todas as informações da compra em uma só tela.

### Funcionalidades

- Cadastro de itens por categoria (material, máquina, ferramenta e serviço)
- Controle de quantidade, valor aprovado, fornecedor e prazo
- Status do pedido: solicitada, cotação, aprovada, comprada e recebida
- Alerta automático de pedidos atrasados (prazo vencido e item não recebido)
- Indicadores: total de pedidos, valor aprovado, pendências e atrasos
- Busca por item ou fornecedor e filtro por status
- Exportação e importação de CSV para backup e transferência entre computadores

### Restrições da empresa atendidas

| Restrição | Como foi resolvida |
|---|---|
| Funcionar nos computadores locais | Página HTML aberta direto no navegador |
| Não depender de internet | Funciona offline depois de salvo |
| Não usar nuvem | Dados no LocalStorage do navegador |
| Não depender de IA | Regras fixas de programação (filtros, cálculos e datas) |
| Sem login individual | Fora do escopo do MVP |
| Sem emissão de notas fiscais | Fora do escopo do MVP |
| Sem conexão com o banco da empresa | Backup manual por CSV |

## Tecnologias

- HTML, CSS e JavaScript
- LocalStorage (persistência local)
- CSV (backup e importação)

## Como usar

**Online:** acesse https://lucascardoso25777.github.io/dashboard-compras-domus/

**Offline:**
1. Baixe o arquivo `index.html`.
2. Dê dois cliques para abrir no navegador.
3. Cadastre uma compra pelo formulário.
4. Use **Exportar CSV** para fazer backup.
5. Em outro computador, copie o HTML e o CSV e use **Importar CSV**.

> Os dados ficam apenas no navegador do seu computador. Nada é enviado para a internet.
> Os dados de exemplo deste projeto são fictícios.

## Documentação

O relatório completo (escopo, requisitos, arquitetura, critérios de sucesso e procedimento recomendado) está na pasta [`docs`](docs/).

## Próximos passos

- Migrar para um banco local mais robusto (SQLite), mantendo a operação offline
- Edição de pedidos e histórico de alterações
- Campos de obra, centro de custo e responsável
- Relatórios mensais por categoria, obra e fornecedor
- Anexos de orçamentos e comprovantes

## Autor

**Lucas Cardoso Santana de Moraes**
Estudante de Análise e Desenvolvimento de Sistemas
[LinkedIn](https://linkedin.com/in/lucascardoso01) · lucas.cardoso.moraes2314@gmail.com

