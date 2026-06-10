# Idempotency Challenge — Baseline

Projeto base para o coding challenge de **endpoint idempotente** (`POST /orders`).
Stack: **Java 17 + Spring Boot 3.3 + H2** (banco em memória).

> Estado inicial: o endpoint cria pedidos **sem nenhuma idempotência**.
> O header `Idempotency-Key` chega no controller, mas é ignorado de propósito —
> é exatamente isso que o candidato precisa implementar.

## Requisitos
- Java 17+
- Maven 3.8+

## Rodar
```bash
mvn spring-boot:run
```
A aplicação sobe em `http://localhost:8080`.

## Smoke test
```bash
curl -i -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: teste-1" \
  -d '{"customerId":"c1","product":"book","quantity":2,"amount":50.0}'
```
Esperado: `201 Created`, corpo com o pedido e header `Location`.

Ou, usando um cliente `.http` (IntelliJ/VS Code REST Client), veja `example.http`:
```http
POST http://localhost:8080/orders
Content-Type: application/json
Idempotency-Key: teste-1

{
  "customerId": "c1",
  "product": "book",
  "quantity": 2,
  "amount": 50.0
}
```

Buscar por id:
```bash
curl -i http://localhost:8080/orders/<UUID>
```

## Console do banco (H2)
- URL: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:ordersdb`
- User: `sa`
- Senha: (vazia)

Útil pra inspecionar a tabela `ORDERS` ao vivo durante a entrevista.

## Estrutura
```
src/main/java/com/example/orders/
├── OrdersApplication.java
├── controller/
│   ├── OrderController.java          # POST /orders, GET /orders/{id}
│   └── GlobalExceptionHandler.java   # 400 de validação
├── service/OrderService.java         # <- ponto de partida do desafio
├── repository/OrderRepository.java
├── domain/Order.java
└── dto/
    ├── CreateOrderRequest.java
    └── OrderResponse.java
```