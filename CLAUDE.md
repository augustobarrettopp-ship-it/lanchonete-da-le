# Lanches da Le: regras para qualquer chat

- Responder em português e curto. O dono (Augusto) usa o celular e enxerga pouco.
- Antes de qualquer alteração: `git pull` na branch main. Nunca enviar uma cópia antiga de um arquivo. Nunca usar push forçado.
- Publicar na main (GitHub Pages). Nunca apagar dados do Firebase.
- Ao alterar o app, devolver o index.html completo.

## Lançamento de notas
Mexer somente em `notas.json` (lista). Acrescentar no fim, sem apagar as anteriores:

```json
{ "id": "2026-12-31-a", "data": "2026-12-31", "total": 95.50,
  "itens": [ { "nome": "Mussarela", "qtd": "2 kg", "valor": 80.00, "validade": "2027-01-15" } ] }
```

- `id` único e nunca reutilizado. `validade` é opcional. `total` é o total da nota (a diferença entra como "outros").
- `qtd` com unidade: kg, g, L, ml ou un.
- `fornecedor` (opcional, texto na nota): aparece no histórico de preço de cada item.
- `nome` como no app: Frango temperado, Mussarela, Presunto, Tomate, Cebola, Carne moída, Milho verde (pacote), Farinha de trigo, Margarina 80%, Caldo de galinha (tablete), Sal, Açafrão, Alho, Coloral, Óleo, Farinha de empanar, BDJ pastéis (congelados), Insulfilme (metro), Bandeja frita (com tampa), Bandeja de mini pizza, Bandeja de fogaça. Nome diferente cria item novo.
- Conferir os itens com o Augusto antes de publicar.
- Corrigir: marcar a nota errada com `"cancelada": true` e lançar outra com id novo.
- O repositório é público: não gravar CPF, CNPJ, endereço nem foto da nota.
