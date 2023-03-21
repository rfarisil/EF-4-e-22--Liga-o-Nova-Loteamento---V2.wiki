![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2 Escolher Serviço

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":4¨*

## 1.3 Deseja Realizar Orçamento Estimado?

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site [A DEFINIR]*

*Caso o projetista escolha Orçamento Conexão, seguirá para a etapa 1.4*




## 1.4 Escolher Entre Loteamento Aéreo ou Subterrâneo 

*Nesta etapa será necessário consultar o cep e número no endpoint (/api/instalação/endereço/{cep}/{numero}):*

![image](https://user-images.githubusercontent.com/124386955/226708454-0505a8d4-94b4-4143-8aa0-854bc2332655.png)


*Também o número prévio da atividade da atividade no endpoint (/api/criarprojeto/consultardadosprojetoprevio?numeroAtividadeProjetoPrevio={numeroAtividadeProjetoPrevio}):*

 
![image](https://user-images.githubusercontent.com/124386955/226708570-984b82ae-3a5a-4030-aea2-db61c994d3a3.png)


## 1.5 Necessária Aprovação Prévia de Projeto?

*Nesta etapa de aprovação prévia de projeto, após passar pelo cadastro reduzido e anexos, será iniciado um protocolo, número de atividade e nota de serviço.  Caso a resposta do Orçamento Estimado seja NÃO, para esta atividade 04 e 22, em regra geral todos os projetos irão passar por aprovação prévia*

## 1.6 Informar Dados do Emprendimento 

*É necessário informar os dados de instalação para montagem do json que iremos criar o projeto*

## 1.7 Informar Dados do Cliente

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/226709747-92268191-f787-484d-b672-9bb1332fb1f9.png)


*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/226709834-3aa48dd1-7960-449c-999d-7e822169485f.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/226709893-badddf0d-374a-4110-a0c9-bd1a08101004.png)

*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*

![image](https://user-images.githubusercontent.com/124386955/226709946-16d226b9-f448-4042-a433-f3391e4febc8.png)


## 1.9 Confirmar Envio do Pedido 1.9 Confirmar Envio do Pedido 


*Necessário informar dados de tarifa e demanda para complemento do json*

### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
  "cd_Classificacao": 4,
  "dt_Ligacao_Prevista": "2023-10-06",
  "ds_Titulo": "Teste S04",
  "cd_Classe": 1,
  "id_Subclasse": 1,
  "id_Finalidade_Uso": 1,
  "vl_carga_total_projetada": 50,
  "Vl_Trafo": 40,
  "nr_lotes": 20,
  "nr_postes": 4,
  "nr_transformadores": 1,
  "vl_potencia_iluminacao_publica": 110,
  "nr_lampadas": 4,
  "Email_Profissional_Responsavel": "teste@teste.com",
  "respostasPerguntasCriacaoProjeto": {
    "ConstrucoesConjuntasObrasInfra": "Sim",
    "LoteamentoPossuiraConstrucoes": "Sim",
    "ExistemLinhasNaAreaEmpreendimento": "Sim",
	"NecessidadeDeslocamentoRede": "Sim",
	"PossuiNumeroPedidoDeslocamento": "Sim",
	"ResponsabilidadeViasOrgaoPublico": "Sim"
  },
  "enderecoInstalacao": {
    "nr_Cep": "14080470",
    "nm_Logradouro": "R VICENTE GOLFETO",
    "nm_Bairro": "JD NOVA ALIANCA",
    "nr_Imovel": "363",
    "ds_Localizacao": "U",
    "cd_Aer": "CAM001",
    "cd_Segmento": 5,
    "cd_Logradouro": 824038,
    "cd_Bairro": 69711,
    "cd_Municipio": 3543402,
    "ds_Latitude": "-10.10",
    "ds_Longitude": "-10.10",
    "Cd_Tipo_complemento": "",
    "Ds_Referencia": "teste",
    "Ds_Complemento": "teste"
  },
  "enderecoCorrespondencia": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
  },
  "enderecoCliente": {
    "nr_Cep": "14080470",
    "nm_Logradouro": "R VICENTE GOLFETO",
    "nm_Bairro": "JD NOVA ALIANCA",
    "nr_Imovel": "363",
    "ds_Localizacao": "U",
    "cd_Aer": "CAM001",
    "cd_Segmento": 5,
    "cd_Logradouro": 824038,
    "cd_Bairro": 69711,
    "cd_Municipio": 3543402,
    "ds_Latitude": "-10.10",
    "ds_Longitude": "-10.10",
    "Cd_Tipo_complemento": "",
    "Ds_Complemento": ""
  },
  "projetoInformacoesAdicionais": {
     "id_finalidade_solic": 30,
	 "nr_Atividade_Deslocamento_Rede": "109876354",
	 "nr_Atividade_Analise_Previa": "109876354",
	 "latitude": "-22.85692",
     "longitude": "-47.04598",
	 "fg_Autoriza_Entrega_Documento_Custo_Obra": true
  },
  "cliente": {
    "tipoPessoa": 1,
    "nomeCompletoCliente": "",
    "nomeFantasia": "fantasia",
    "nomeCliente": "Jose",
    "sobrenomeCliente": "Santos",
    "RazaoSocial": "Empresa",
    "cpf": "",
    "cnpj": "05156736000177",
    "dataNascimento": "1990-09-06T18:39:35.502Z",
    "telefone": "19983765345",
    "celular": "19998376546",
    "email": "teste@teste.com",
    "clienteNumeroPN": "715245676",
    "rg": "123"
  },
  "contatoComercial": {
    "nome": "ANDRÉ",
    "sobrenome": "MUNIZ",
    "email": "andremuniz@gmail.com",
    "cpf": "210.497.288-40",
    "telefone": "(19) 3945-3652",
    "celular": "(19) 99352-4367"
  },
  "RepresentanteLegal": {
    "Nome": "José da Silva",
    "Cargo": "Engenheiro",
    "Email": "a@a.com",
    "Cpf": "11234567890",
    "Rg": "1234567"
  }
}


```

</p>
</details>

## 1.10 Anexar Arquivos 

*Nesse momento será apresentado a tela para confirmação do pedido que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/226710361-92c8f193-2449-4b5f-ba0d-000093efbb61.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/226710432-c6b8f363-de49-4194-9c56-c85f6b5f02f7.png)


## 1.11 SOLICITAC 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://user-images.githubusercontent.com/124386955/226710580-aa1940bc-c01e-48d2-b6ff-95bf1a30b874.png)

![image](https://user-images.githubusercontent.com/124386955/226710603-f50c2d88-fbb5-416c-97ae-47e3f7aa926c.png)

![image](https://user-images.githubusercontent.com/124386955/226710624-864f0c07-83f7-453e-9ba7-5c32e8b8d704.png)

![image](https://user-images.githubusercontent.com/124386955/226710656-5389e141-1c72-45d0-bb61-6d463c4de1a7.png)

![image](https://user-images.githubusercontent.com/124386955/226710682-95e06e44-6a3c-42c5-a2fb-b01aba2e3f82.png)

![image](https://user-images.githubusercontent.com/124386955/226710709-39b01be0-4ae7-4bd1-8bce-2901efbcd4da.png)

![image](https://user-images.githubusercontent.com/124386955/226710741-b7ef645d-91e3-44b1-b78b-cc4a352a4120.png)

![image](https://user-images.githubusercontent.com/124386955/226710766-ff5495d2-1148-4323-9d1a-12c6e5b6e343.png)

*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*

![image](https://user-images.githubusercontent.com/124386955/226710857-1ea8dc5f-98e2-4bb8-8ecd-d4285276ae04.png)





🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F04%20e%2022%20%2D%20Liga%C3%A7%C3%A3o%20Nova%20Loteamento&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)