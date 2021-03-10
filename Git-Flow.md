# Git Flow

## Nomenclatura de branch 

A branch do projeto deve seguir a seguinte nomenclatura: 

* Quando for uma funcionalidade nova: feat_<numero_da_task>_descricao
* Quando for um bug/correção: fix_<numero_da_task>_descricao

## O Fluxo de sequencia para ir para master 

Após ter feitos as branchs de correções ou novas funcionalidades devemos criar uma branch de release e em seguida criar o MR para esta nova branch das funcionalidades que devem subir. 

Esta branch de release deve atualizar a documentação do projeto (demonstrando as novas funcionalidades) e mudar a versão do script. 