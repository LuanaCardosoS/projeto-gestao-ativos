# Controle de Ativos - Sala de Aula 💻

**Status do Projeto:** Em desenvolvimento / Fase de Planejamento e Documentação.

---

## Sobre o Projeto

Este projeto consiste em uma aplicação web desenvolvida para realizar o **controle de inventário e gerenciamento de ativos** (computadores, periféricos e equipamentos) de uma sala de aula/laboratório. 

A ideia surgiu da necessidade real de organizar e rastrear os recursos tecnológicos e físicos utilizados no dia a dia, evitando perdas e facilitando a manutenção preventiva dos equipamentos.

### Objetivo e Impacto Social
O sistema está sendo projetado com foco nos requisitos da secretaria e coordenação da escola. O objetivo final é entregar uma solução funcional que possa ser implementada na instituição para otimizar a gestão interna após a conclusão do projeto.

---

## Levantamento de Requisitos (Secretaria)

Baseado nas necessidades da escola, o sistema precisa atender aos seguintes pontos:
1. **Rastreabilidade:** Saber exatamente em qual bancada ou sala cada notebook/computador está.
2. **Histórico de Danos:** Registrar quando um aluno quebra um periférico (mouse, teclado) para que a secretaria saiba o que precisa ser reposto.

---

## Funcionalidades Planejadas

- [ ] **Cadastro de Ativos:** Registro de equipamentos com número de série, modelo, marca, estado de conservação e localização.
- [ ] **Histórico de Movimentação:** Registro de entradas, saídas e transferências de equipamentos entre salas.
- [ ] **Controle de Manutenção:** Registro de computadores com defeito, histórico de reparos e status (Disponível, Em Manutenção, Danificado).
- [ ] **Relatórios Simples:** Visualização rápida do total de ativos em pleno funcionamento e itens que precisam de atenção.

---

## Tecnologias Pretendidas

Como o projeto está na fase inicial de arquitetura, as tecnologias estudadas para o desenvolvimento são:

- **Frontend:** HTML5, CSS3, JavaScript
- **Base de Dados & Requisitos:** Google Sheets (Contém o inventário atual dos dispositivos, dashboards e histórico de movimentações da sala).
- **Editor de Código:** VS Code 

---

## Estrutura do Repositório (Atual)

* `index.html` -> Tela de login inicial do sistema.
* `/css/styles.css` -> Estilização da interface.
* `/documentacao/banco_de_dados.md` -> Arquivo de texto explicando a estrutura das abas da planilha que servem de base para o sistema.

---

## Autoria

- **Luana Cardoso** - Aluna de Análise e Desenvolvimento de Sistemas (ADS).
- LinkedIn: [LinkedIn](linkedin.com/in/luanacardosos/)
