# e-Agendas - API Consulta

Esta é uma API pública e somente de leitura, disponível para qualquer cidadão. 
Com ela é possível consultar órgãos, cargos, agentes públicos obrigados, compromissos, afastamentos, 
substituições, viagens, presentes e hospitalidades registrados no e-Agendas.

> A lista completa de consultas, filtros e campos retornados está em **[Consultas disponíveis](./consultas.md)**.

## URL da API
- Ambiente de Produção: https://eagendas.cgu.gov.br/api/v2
- Ambiente de Treinamento: https://eagendastreinamento.cgu.gov.br/api/v2

## Pré-requisitos

- Token de acesso 

Para utilizar a API, é necessário um token. 
Siga as instruções abaixo para gerar seu próprio token:

1. Faça login no sistema: [produção](https://eagendas.cgu.gov.br) ou [treinamento](https://eagendastreinamento.cgu.gov.br)
2. Clique no seu nome e acesse a opção 'Meus dados'
   ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/70737104-ad13-4f23-9959-67e981a14456)

3. Acesse o menu 'Meus tokens' e gere um novo token
   ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/b174bbfd-a3ac-465c-b1b3-f48cc2a9e5fc)
  
> Lembre-se de guardar esse token, pois ele não poderá ser mostrado novamente.

Observações sobre o token:

- O token permite somente consultas.
- Cada ambiente tem seu próprio token: o token criado no treinamento não funciona em produção, e vice-versa.
- Ao gerar um novo token, todos os anteriores são excluídos.
- A opção 'Meus tokens' não aparece para quem está usando o perfil de assistente técnico ou de gestor de agenda.
- O token é pessoal. Não o compartilhe nem o publique em códigos ou páginas.

## Como fazer uma requisição

Envie o token no cabeçalho `Authorization` e informe `Accept: application/json`:

```bash
curl "https://eagendas.cgu.gov.br/api/v2/orgaos?sigla=CGU" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

### Respostas

Quando a consulta encontra dados, `sucesso` é `true` e os registros vêm em `resposta`:

```json
{
  "sucesso": true,
  "resposta": {
    "orgaos": [
      {
        "id": 832,
        "codigo_uorg": "214460",
        "nome": "Controladoria-Geral da União",
        "sigla": "CGU",
        "situacao": "Ativo",
        "classificacao_administrativa": "Administração Pública Direta",
        "data_criacao_orgao": "01-01-1900",
        "data_ativacao_eagendas": "16-09-2022",
        "data_inativacao_eagendas": null
      }
    ]
  }
}
```

Quando não há dados ou algum filtro está incorreto, `sucesso` é `false` e o motivo vem em `mensagem`:

```json
{
  "sucesso": false,
  "mensagem": "Não existe informação disponível para esta requisição",
  "data-hora": "2026-12-24 10:23:38"
}
```

> **[IMPORTANTE]** Nesses casos o código HTTP também é `200`. Verifique sempre o campo `sucesso`.

| Código HTTP | Significado |
|---|---|
| `200` | Requisição processada. Verifique o campo `sucesso` |
| `401` | Token não informado, inválido ou excluído |
| `403` | O token não tem permissão para a consulta |
| `500` | Erro na requisição, por exemplo um texto no lugar de um id numérico |
| `503` | Limite de requisições excedido, sistema em atualização ou API indisponível |

### Limite de requisições

Cada usuário pode fazer até **60 requisições por minuto** e **500 por hora**. 
Ao passar do limite, a API responde com o código `503`. Aguarde alguns minutos antes de tentar novamente.

## Testes

É possível testar a API por meio do swagger ou qualquer sistema de teste de API, 
ou ainda diretamente usando _curl_.

### Swagger

Para utilizar o swagger, siga os passos abaixo:

1. Acesse a página do swagger: [https://eagendas.cgu.gov.br/api/docs](https://eagendas.cgu.gov.br/api/docs)
   ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/fa5719bc-de71-40ae-a64f-cedb3451dfd8)

2. Autorize o acesso utilizando o token do usuário, conforme instruções abaixo:
  - Clique em Authorize:
     ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/a55713d9-9e20-412b-a2d6-69d5bd44f042)

  - Insira o token no campo 'value' e clique em '_Authorize_'
     ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/6bf4cd30-c818-4cc9-b726-60bbdf0d0ec5)

> **[IMPORTANTE]** O swagger utiliza **o ambiente de Treinamento**, portanto o token que deve ser utilizado aqui deve ser criado no ambiente de treinamento.

3. Teste uma requisição:
  - Clique na requisição desejada e clique em '_Try it out_':
    ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/43369518-a6ca-40d1-ad18-cfbe5e0b06d7)

  - Clique em '_Execute_'
    ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/90249192-8127-41a0-b6e3-a371cef3a8a2) 

### Postman

Você também pode utilizar o [Postman](https://www.postman.com/), 
que oferece uma versão pessoal gratuita, para testar a API do e-Agendas. 

Para facilitar os testes, disponibilizamos arquivos a serem importados no Postman:

- [Variáveis](./postman/e-Agendas%20-%20treinamento%20-%20v2.postman_environment.json)
- [Rotas da API](./postman/e-Agendas%20-%20v2%20-%20Consulta.postman_collection.json)

Siga os passos abaixo para importar e configurar o Postman:

1. Importe os arquivos
  - Clique em '_import_':
   ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/e7888792-6b6a-438e-a281-523dd8cfe46e)

  - Cole a **URL** nesta caixa:

    ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/5b50886f-9429-42ad-a624-4c55186880b8)

> **[IMPORTANTE]** Siga o passo para cada uma das URLs abaixo:
> - https://raw.githubusercontent.com/cgugovbr/eagendas-publico/main/api-consulta/postman/e-Agendas%20-%20treinamento%20-%20v2.postman_environment.json
> - https://raw.githubusercontent.com/cgugovbr/eagendas-publico/main/api-consulta/postman/e-Agendas%20-%20v2%20-%20Consulta.postman_collection.json
 
2. Cole seu token, criado no ambiente de treinamento, no campo abaixo e clique em '_save_':
   ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/b0d57bf3-511f-4d34-a5b7-5d961794ad31)

3. Teste uma requisição
  - Selecione a variável que foi importada
    ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/68899c8e-a24d-42d4-bef7-f5a3149cfc6b)

  - Escolha uma requisição para teste e clique em '_Send_'
    ![image](https://github.com/cgugovbr/eagendas-publico/assets/905951/a79c313f-464a-4560-bafd-ea846e17f49a)

> Para consultar o ambiente de produção, altere a variável `url` para `https://eagendas.cgu.gov.br` e use um token criado em produção.

### Curl

Para testar a API via _curl_, utilize o código abaixo com o seu token de acesso.

```bash
curl -XGET https://eagendastreinamento.cgu.gov.br/api/v2/objetivos-compromissos -H "Accept: application/json" -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

Se tiver o [_jq_](https://jqlang.org/) instalado, acrescente `| jq` ao final do comando para ver a resposta formatada.

## Dúvidas

Em caso de dúvidas ou problemas, entre em contato pelo e-mail eagendas@cgu.gov.br.
