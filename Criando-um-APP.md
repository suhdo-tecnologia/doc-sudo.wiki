# Introdução

O App são funções específicas dentro do sistema, a idéia é que ele se resolva sozinho dentro do smartCrud.

1. Desenhar tabelas do banco de dados
2. Criar tabelas no banco de dados


### Banco de dados
#### Nova tabela
Existem alguns campos obrigatórios para criar uma tabela no banco, veja a query abaixo:

    --
    -- Cria tabela `teste`
    --
    
    CREATE TABLE IF NOT EXISTS `teste` (
      `id` int(11) NOT NULL,
      `status` int(11) NOT NULL,
      `created_by` int(11) NOT NULL,
      `updated_by` int(11) NOT NULL,
      `created` datetime NOT NULL,
      `updated` datetime NOT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    
    --
    -- Índices de tabela `teste`
    --
    ALTER TABLE `teste`
      ADD PRIMARY KEY (`id`);
    --
    -- AUTO_INCREMENT de tabela `teste`
    --
    
    ALTER TABLE `teste`
      MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

