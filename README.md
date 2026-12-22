# Configuração e descoberta de serviços

<!-- fluxo -->
## Descoberta e configuração de serviços

Com Java 21 e Maven, execute `mvn spring-boot:run`. A aplicação reúne Eureka e Spring Cloud Config na porta 8080. No teste local, o servidor usou uma cópia Git local, com a verificação de compatibilidade do Spring Cloud desativada e o processamento de anotações desabilitado na compilação.

### Regras de negócio

- O servidor não se registra como cliente de si mesmo e não busca o registro de outra instância.
- O Config Server procura arquivos em `config` para a aplicação e o perfil solicitados. A consulta de demonstração retornou uma lista vazia de fontes.
- O Eureka está configurado com autopreservação desativada. A captura mostra o registro local sem clientes externos.

### Fluxo HTTP verificado

| Etapa | Ação | Requisição | HTTP |
| ---: | --- | --- | ---: |
| 1 | Consultar registro de serviços | `GET /eureka/apps` | 200 |
| 2 | Consultar configuração | `GET /demo/default` | 200 |

### Swagger e exemplos

O [contrato OpenAPI](docs/fluxo/openapi.json) reúne as operações do exemplo e as respostas da execução local em `http://127.0.0.1:8080`.

<details>
<summary>Abrir o contrato no Swagger UI local</summary>

Na raiz do repositório, execute o comando abaixo e abra [o Swagger UI](http://127.0.0.1:8091). O contêiner serve a documentação. Inicie a aplicação separadamente para consultar as rotas. As chamadas pelo navegador dependem das permissões de origem da API.

```sh
docker run --rm -p 127.0.0.1:8091:8080 \
  -v "$PWD/docs/fluxo:/exemplos:ro" \
  -e SWAGGER_JSON=/exemplos/openapi.json swaggerapi/swagger-ui
```

</details>

**1. Swagger UI com as operações de descoberta e configuração de serviços**

![Swagger UI com as operações de descoberta e configuração de serviços](docs/fluxo/1.png)

**2. Consultar registro de serviços no Swagger UI**

![Consultar registro de serviços no Swagger UI](docs/fluxo/2.png)
<!-- /fluxo -->
