# Vendas Demo · Power BI

Projeto PBIP para praticar revisão de mudanças no Power BI pelo GitHub. O relatório mostra receita mensal, receita por categoria, lucro bruto, margem bruta e unidades vendidas.

## Abrir o projeto

1. Clone o repositório ou baixe e extraia o ZIP da branch que contém este exemplo.
2. Abra `pbip-vendas/VendasDemo.pbip` em uma versão recente do Power BI Desktop.
3. Clique em **Página Inicial > Atualizar** para carregar os dados fictícios na primeira abertura. As consultas Power Query usam apenas dados embutidos e não exigem login, banco de dados ou arquivos locais.

## Editar pelo GitHub

- Em `VendasDemo.SemanticModel/definition/tables/Vendas.tmdl`, você pode alterar medidas DAX e a geração dos 72 registros de venda.
- `Produtos.tmdl` contém os seis produtos de exemplo e seus preços e custos unitários. `Calendario.tmdl` cobre todos os dias de 2025.
- Em `VendasDemo.Report/definition/pages/visao_geral/visuals/`, cada visual tem seu próprio arquivo JSON.

Crie uma branch, faça commit e abra um pull request para revisar o diff. Para ver a mudança localmente, faça checkout da branch e abra o PBIP novamente. Atualize os dados se a consulta Power Query mudou.

[Documentação do formato PBIP no Microsoft Learn](https://learn.microsoft.com/pt-br/power-bi/developer/projects/projects-overview).
