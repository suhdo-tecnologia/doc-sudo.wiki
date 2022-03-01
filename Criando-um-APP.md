# Introdução

O App são funções específicas dentro do sistema, a idéia é que ele se resolva sozinho dentro do smartCrud.

## Criando um APP novo
1. Pensa/Desenhar tabelas do banco de dados
2. Criar tabelas no banco de dados
3. Criar pasta na aplicação com estrutura padrão
4. Criar HTML do form-base.php
5. Configurar datatables dashboard.php
6. Configurar menu json

### Estrutura de Pasta padrão
    .
    ├── apps
       └── nomedoapp
           ├── controlers
           │   ├── main.php
           │   ├── form.php
           │   └── plugin.php
           ├── views
           │   ├── dashboard.php
           │   ├── form-base.php
           │   └── ...
           ├── actions
           ├── js
           ├── css
           ├── json
           │   ├── context-menu-dashboard.json
           │   └── context-menu-form.json
           └── sql
*Nome do app e nome da pasta tem que ser igual ao nome da tabela no banco de dados (em lowcase e sem espaços)


### Banco de dados
#### Nova tabela
Existem alguns campos obrigatórios para criar uma tabela no banco, veja a query abaixo:

    --
    -- Cria tabela `tablename`
    --
    
    CREATE TABLE IF NOT EXISTS `tablename` (
      `id` int(11) NOT NULL,
      `status` int(11) NOT NULL,
      `created_by` int(11) NOT NULL,
      `updated_by` int(11) NOT NULL,
      `created` datetime NOT NULL,
      `updated` datetime NOT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    
    --
    -- Índices de tabela `tablename`
    --
    ALTER TABLE `tablename`
      ADD PRIMARY KEY (`id`);
    --
    -- AUTO_INCREMENT de tabela `tablename`
    --
    
    ALTER TABLE `tablename`
      MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;


### Menu config .json

**context-menu-form.json**

    {
     "btnPrimary":[
      {
       "label":"Salvar",
       "class":"btn-submit"
      }
     ],
     "btnDropdown":
      [
       {
       "label":"Enviar Convite",
       "link":"javascript:void(0)",
       "class":"",
       "prop":"data-bs-toggle=\"modal\" data-bs-target=\"#ModalReenvio\"",
       "divider":"false"
       },
       {
       "label":"Upload Voucher PDF",
       "link":"javascript:void(0)",
       "class":"",
       "prop":"data-bs-toggle=\"modal\" data-bs-target=\"#uploadVoucherModal\"",
       "divider":"false"
       },
       {
       "label":"Recuperar Senha",
       "link":"javascript:void(0)",
       "class":"btn-modal-recupera",
       "prop":"data-bs-toggle=\"modal\" data-bs-target=\"#recuperarSenhaModal\"",
       "divider":"true"
       },
       {
       "label":"Ver Timeline",
       "link":"javascript:void(0)",
       "class":"",
       "prop":"data-bs-toggle=\"modal\" data-bs-target=\"#ModalTimeline\"",
       "divider":"false"
       },
       {
       "label":"Excluir",
       "link":"javascript:void(0)",
       "class":"link-remove",
       "prop":"data-bs-toggle=\"modal\" data-bs-target=\"#removeModal\"",
       "divider":"true"
       },
       {
       "label":"Fechar",
       "link":"javascript:location.href=Routes().app;",
       "class":"link-remove",
       "prop":"",
       "divider":"false"
       }
      ]
    }

**context-menu-dashboard.json**

    {
    	"header":{
    		"title":"Participantes"
    	},
    	"btnPrimary":[
    		{
    			"label":"Novo",
    			"class":"btn-new"
    		}
    	],
    	"btnDropdown":
    		[
    			{
    			"label":"Importar Convidados",
    			"link":"javascript:void(0)",
    			"class":"btn-import",
    			"prop":"data-bs-toggle=\"modal\" data-bs-target=\"#importaModal\"",
    			"divider":"false"
    			},
    			{
    			"label":"Convidar pendentes",
    			"link":"javascript:void(0)",
    			"class":"",
    			"prop":"data-bs-toggle=\"modal\" data-bs-target=\"#convidaModal\"",
    			"divider":"false"
    			},
    			{
    			"label":"Reenviar convites",
    			"link":"javascript:void(0)",
    			"class":"",
    			"prop":"data-bs-toggle=\"modal\" data-bs-target=\"#reconvidaModal\"",
    			"divider":"false"
    			}
    		]
    }