🛒 Projeto: Loja Virtual com Sistema de Delivery
📝 Descrição do Projeto
Este projeto consiste no modelo de banco de dados relacional (EER) para uma Loja Virtual que incorpora um Sistema de Delivery. O objetivo é gerenciar o ciclo completo de vendas, desde o cadastro de clientes e pedidos, até a logística de entrega e a alocação de responsabilidade por ordens de serviço.

🗄️ Estrutura do Banco de Dados
O modelo de dados foi desenvolvido utilizando o MySQL Workbench e é composto pelas seguintes entidades principais:

Entidades Core (Vendas e Clientes):
Cliente: Armazena as informações básicas dos clientes (Nome, CPF, Contato).

Pedido: Representa a transação de compra, vinculada a um Cliente (Serviço, Descrição, Data de solicitação).

Pagamento: Detalha a forma de pagamento de um Pedido (Tipo, Valor pago).

Entidades de Logística e Serviços (Delivery):
Entrega: Gerencia a logística de entrega de um Pedido (Status, Custo/Frete, Valor de pedido).

OrdemDeServico: Usada para gerenciar demandas de serviço, possivelmente relacionadas à preparação ou suporte do pedido/entrega (Status).

Entidades de Gestão Interna:
Responsavel: Pessoas ou áreas internas que podem ser alocadas a tarefas (Nome, Nível Hierárquico, Departamento).

Pedido_has_Responsavel: Tabela de relacionamento N:M que associa o Pedido aos Responsáveis envolvidos.

🛠️ Tecnologias Utilizadas
Banco de Dados: MySQL

Modelagem: MySQL Workbench

⚙️ Como Utilizar (Setup Mínimo)
Pré-requisitos: Certifique-se de ter o MySQL Server instalado e rodando.

Importar o Modelo: Importe o arquivo .mwb (ou gere o script SQL a partir do diagrama) no MySQL Workbench.

Criação do Schema: Execute o script SQL para criar o schema (mydb) e todas as tabelas.

Conexão: Configure a string de conexão na sua aplicação backend para interagir com o banco de dados recém-criado.
