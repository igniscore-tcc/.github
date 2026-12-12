# Igniscore

Plataforma multi-tenant de gestão comercial para empresas do setor de prevenção e combate a incêndio, desenvolvida como Trabalho de Conclusão de Curso (TCC) do curso técnico em Desenvolvimento de Sistemas.

O sistema centraliza clientes, produtos, vendas e vencimentos de equipamentos, com dashboard de indicadores para acompanhar a operação e evitar prazos perdidos.

## Repositórios

- **[igniscore-back](https://github.com/igniscore-tcc/igniscore-back)** — API GraphQL em Java 21 e Spring Boot 3, com Spring Security, JWT, PostgreSQL, JPA/Hibernate, Redis e Docker.
- **[front-end](https://github.com/igniscore-tcc/front-end)** — interface em TypeScript, publicada na Vercel.
- **[igniscore-automation](https://github.com/igniscore-tcc/igniscore-automation)** — automações em Python.
- **[documentation](https://github.com/igniscore-tcc/documentation)** — documentação do projeto.

## Funcionalidades

- Gestão de clientes, produtos e vendas
- Controle de vencimentos, com indicadores de vencidos e próximos do vencimento
- Dashboard com KPIs operacionais e financeiros
- Multi-tenancy com isolamento de dados por empresa
- Autenticação e autorização com JWT e Spring Security
- Cache Redis, paginação, soft delete e validações de negócio

## Stack

Java 21 · Spring Boot · GraphQL · PostgreSQL · Redis · TypeScript · Docker

## Equipe

Projeto desenvolvido por Anderson Gama Silva, Gabriel Sponchiado, Gabriel Benedetti, Guilherme Gonçalves Silva e Gustavo Aristides do Carmo, com orientação do Prof. Emerson Rodrigo Baião.
