Sempre a referência é o nome do campo da tabela do banco de dados, toda a documentação abaixo é com o contexto de uma tabela

## Select list
Cria um select de forma simplificada (Automaticamente faz o foeach)

### Estrutura
dynamicSelect('select_name','option_value','option_text','table_name','option_value_selected')

**select_name** (Nome do campo do tipo select)
O nome do campo na tabela

**option_value** (Atributo value)
O atributo de valor dentro da opção do select, em qual campo da tabela vamos listar o valor

**option_text** (Texto de exibição)
O texto referência para cada valor a ser atualizado ou inserido na tabela, o texto que o usuário vê no campo select

**table_name** (nome da tabela de contexto)
O nome da tabela estrangeira terá relação.

**option_value_selected** (Valor retornado caso já preenchido)
Se o usuário está salvando um registro já preenchido, retorna o valor salvo no banco

Exemplo (Em uma tabela chamada category):
`<?=Components::dynamicSelect('category','id','description','category',$value->category)?>`