# Toolbox Java

API REST em Java 21 e Spring Boot para converter imagens em PDF e gerar QR Codes. O PostgreSQL registra o resultado e o tempo de processamento de cada operação.

## Funcionalidades

- Conversão de imagens PNG e JPEG em PDF com Apache PDFBox.
- Geração de QR Codes em PNG a partir de texto ou URL com ZXing.
- Auditoria de processamento em PostgreSQL.
- Interface web simples e testes com JUnit, Mockito e MockMvc.

## Executar localmente

**Pré-requisitos:** JDK 21, Docker com Docker Compose e um terminal na raiz do repositório. O Maven Wrapper acompanha o projeto.

```bash
docker compose up -d
./mvnw spring-boot:run
```

A API fica disponível em http://localhost:8080. O PostgreSQL usa a porta local `5433`, mapeada para a porta `5432` no contêiner. No Windows, use `.\mvnw.cmd` no lugar de `./mvnw`.

## Experimentar a API

| Método | Endpoint | Entrada | Saída |
| --- | --- | --- | --- |
| POST | `/api/v1/conversions/image-to-pdf` | Campo multipart `file` com PNG ou JPEG | PDF |
| GET | `/api/v1/qrcodes` | `text` obrigatório. `width` e `height` opcionais, ambos com padrão de 300 px | PNG |

```bash
curl --fail --form 'file=@imagem.png' http://localhost:8080/api/v1/conversions/image-to-pdf --output imagem.pdf

curl --fail --get --data-urlencode 'text=https://github.com/joaofellipe-dev' http://localhost:8080/api/v1/qrcodes --output qrcode.png
```

Com a API em execução, abra [index.html](src/main/resources/templates/index.html) no navegador a partir do arquivo local para testar as duas operações e baixar os arquivos.

## Consultar a auditoria

A tabela `processing_audit` guarda o tipo da operação, o nome do arquivo ou recurso, o tamanho da entrada, a duração, o status e a data do registro.

```bash
docker compose exec -T postgres psql -U postgres -d toolbox_db -c 'SELECT operation_type, duration_ms, status FROM processing_audit ORDER BY id DESC LIMIT 5;'
```

Exemplo ilustrativo de um registro retornado pela consulta:

| operation_type | duration_ms | status |
| --- | ---: | --- |
| IMAGE_TO_PDF | 42 | SUCCESS |

## Rodar os testes

```bash
./mvnw test
```

**Stack:** Java 21, Spring Boot, Spring Data JPA, PostgreSQL, Docker Compose, Maven, Apache PDFBox e ZXing.
