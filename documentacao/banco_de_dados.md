# Estrutura do Banco de Dados Atual (Google Sheets)

Este documento mapeia como as informações estão organizadas atualmente nas abas da nossa planilha do Google Sheets. Essa estrutura serve como base de dados e levantamento de requisitos para a construção da aplicação web.

---

## Tabelas de Armazenamento de Dados

Estas abas guardam os dados brutos que o sistema web precisará ler, cadastrar e atualizar:

* **Inventário Principal:** Cadastro e consulta dos equipamentos pertencentes à sala de informática. Contém informações essenciais como: `ID`, `Número de Série`, `Tipo de Equipamento`, `Marca/Modelo`, `Estado de Funcionamento`, `Localização` e `Situação atual`.
* **Log de Movimentação:** Registra todo o histórico de entradas, saídas e transferências de equipamentos, além de mostrar a disponibilidade dos ativos em tempo real. Contém colunas como: `Data da Movimentação`, `Equipamento Movimentado`, `Tipo de Movimentação`, `Responsável` e `Observações`.
* **Inventário Equipamentos Legados:** Consulta de estado dos equipamentos mais antigos pertecentes à sala de informática. Informa os ativos que aguardam triagem e a última data de teste. Contém as seguintes colunas: `ID`, `Número de Série`, `Tipo de Equipamento`, `Marca/Modelo`, `Especificações Técnicas`, `Status do Teste`, `Condição Física`, `Resultado dos Teste`, `Destinação Sugerida` e `Data da Triagem`.
* **Inventário de Fones:** Quantidade total de fones disponíveis na sala de informática. Contém informações sobre `Estado` e `Observação`. Além do resumo de conteúdo de cada caixa/lote.
* **Testes de Equipamentos (chamado técnico):** Registro de testes realizados nos ativos e abertura de chamados para manutenção.
* **Histórico de Afastamento:** Registro de equipamentos que foram retirados de circulação temporária ou permanentemente.

---

## Abas de Interface e Relatórios (Lógica da Planilha)

Estas abas contêm automações e visualizações da própria planilha. No sistema web, elas serão transformadas em telas, componentes de código e consultas no banco:

* **Manual do Sistema:** Orientação e documentação sobre a organização e regras de uso do sistema.
* **Consulta Rápida:** Tela de busca para pesquisar equipamentos a partir de seu ID e visualizar dados específicos rapidamente.
* **Dashboard Geral:** Apresenta uma visão gráfica e resumida da situação macro de todos os equipamentos para a secretaria/coordenação.
* **Banco de Dados / Identificação de Equipamentos:** Abas de suporte técnico da planilha para cálculos, validações de dados e padronização de nomenclaturas.

🔗 [Clique aqui para visualizar a planilha de referência](https://docs.google.com/spreadsheets/d/13H-3Popa3_fHj_Ej5E1f2EcqRts_IJ3oVMzNNVZbU8s/edit?usp=sharing)