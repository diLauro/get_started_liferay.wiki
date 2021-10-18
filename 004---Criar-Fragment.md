# Criar Fragment

> Nescessário ter instalado Generator Liferay Fragments - vide [Pré Requisitos](https://github.com/diLauro/get_started_liferay/wiki/001---Confirgura%C3%A7%C3%B5es---Pr%C3%A9-requisito)

 
## Criar Fragmento

1. Executar script `yo liferay-fragments`

2. Responder as perguntas para criação

3. Dentro da pasta do Fragments - Collection: `yo liferay-fragments:collection` ou `npm run add-collection`

4. Dentro da pasta da Collection - Fragment: `yo liferay-fragments:fragment` ou `npm run add-fragment`

Attributos:  `data-lft-editable`

Elements Includes:   
* Text: `data-lft-editable-type="rich-text"`
* Text: `data-lft-editable-type="text"`
* Images: `data-lft-editable-type="images"`
* Liks: `data-lft-editable-type="link"`
* HTML: `data-lft-editable-type="html"`

## Importar Fragmento

1. `yo liferay-fragments:import` ou `npm run import`

