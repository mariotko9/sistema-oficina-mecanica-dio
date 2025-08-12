# 🔧 Esquema Conceitual – Sistema de Oficina Mecânica

Este projeto representa o *modelo conceitual* de um sistema de controle de ordens de serviço (OS) em uma oficina mecânica. O objetivo é modelar as entidades e relacionamentos com base nos dabos coletados, para posterior implementação em banco de dados relacional.

## 🧠 Contexto

- Clientes levam seus veículos à oficina para consertos ou revisões
- Uma equipe de mecânicos avalia o veículo e preenche uma OS com os serviços e peças necessárias
- O cliente autoriza os serviços antes da execução
- Os valores dos serviços vêm de uma tabela de mão-de-obra
- A mesma equipe executa os serviços
- O sistema precisa controlar OSs, peças, serviços, veículos e equipes

## 📊 Entidades Principais

- *Cliente*: nome, telefone, email
- *Veículo*: placa, modelo, marca, ano, vinculado ao cliente
- *Mecânico*: nome, endereço, especialidade
- *Equipe*: composta por vários mecânicos
- *Ordem de Serviço (OS)*: número, data de emissão, status, valor total, veículo atendido
- *Serviço*: descrição, valor de referência
- *Peça*: nome, valor unitário

## 🔗 Relacionamentos

- Cliente possui vários veículos
- Cada OS está associada a um veículo e a uma equipe
- A equipe é composta por vários mecânicos (relação N:M)
- Uma OS pode conter vários serviços e peças
- Cada serviço precisa ser autorizado e executado

## 🖼️ Esquema Conceitual

O diagrama está disponível em:  
📁 `./esquema/oficina_esquema.drawio.png`

> Criado no [draw.io](https://app.diagrams.net) com base nos dados coletados.

## 🚀 Licença

Projeto educacional – desafio de modelagem de banco de dados conceitual (DIO).
