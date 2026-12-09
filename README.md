# 🔧 Banco de Dados: Oficina Mecânica

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

Modelagem e implementação de um **banco de dados relacional** para uma oficina mecânica, desafio do bootcamp da **DIO**.

## 📌 Contexto

O sistema controla clientes, veículos, mecânicos, ordens de serviço e os serviços executados em cada ordem.

## 🧩 Modelo lógico

Entidades:

- Cliente
- Veículo
- Mecânico
- Ordem de Serviço
- Serviço
- Item de Ordem de Serviço

Os relacionamentos usam chaves estrangeiras para garantir a integridade referencial.

## 📂 Scripts

| Arquivo | Conteúdo |
| --- | --- |
| `script.sql` | Criação do banco e das tabelas |
| `insert.sql` | Dados de teste |
| `selects.sql` | Consultas com `SELECT`, `WHERE`, `ORDER BY`, `HAVING`, `JOIN` e atributos derivados |

## ▶️ Como executar

Em um servidor MySQL (ou MariaDB), rode os scripts nesta ordem:

```bash
mysql -u root -p < script.sql
mysql -u root -p < insert.sql
mysql -u root -p < selects.sql
```

## 🔎 Perguntas que as consultas respondem

- Quais clientes e veículos estão cadastrados?
- Qual a situação de cada ordem de serviço?
- Qual o valor total de cada ordem?
- Quais serviços são mais executados?

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
