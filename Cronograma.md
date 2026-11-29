# Docking Report - Projeto Pyladies 2026
Projeto para desenvolver um pacote python que organiza os resultados de docking de vários ligantes e receptores.

# 📅 Cronograma de Desenvolvimento — Docking Report

**Projeto:** Docking Report — Gerador Automático de Relatórios de Docking Molecular  
**Grupo:** PyLadies  
**Período:** 18/10/2026 a 06/12/2026

## 🎯 Objetivo geral

Desenvolver uma ferramenta em Python capaz de ler estruturas de proteínas em formato PDB ou mmCIF (obtidas do banco de dados RCSB PDB), calcular o RMSD entre elas, organizar os resultados em tabelas e gráficos e exportá-los em CSV e PNG. A ferramenta compara a mesma proteína em estruturas diferentes (com ou sem ligante,aberta ou fechada, mutantes) e proteínas homólogas, com dois modos de pareamento dos resíduos: por número de resíduo ou por alinhamento de sequência.

## 🗓️ Etapas do projeto

### 1. 08/11 — Planejamento e leitura dos arquivos

**Objetivo:** compreender o formato dos arquivos de saída do AutoDock Vina e estruturar o projeto.

- [X] Definir os objetivos e os requisitos mínimos do programa.
- [X] Conhecer a estrutura dos arquivos de saída de Docking Molecular.
- [X] Selecionar ou criar arquivos de exemplo para os testes.
- [X] Identificar as informações que serão extraídas, como número da pose, energia de afinidade e valores de RMSD, quando disponíveis.
- [X] Criar a estrutura inicial do repositório no GitHub.
- [X] Implementar a leitura de um arquivo individual.

**Entrega:** repositório inicial e protótipo capaz de ler um arquivo de saída.

### 2. 16/11 — Extração e organização dos resultados

**Objetivo:** desenvolver o processamento automático de múltiplos arquivos.
- [X] Processar arquivos de diferentes ligantes e receptores.
- [X] Calcular RMSD

**Entrega:** script capaz de processar vários arquivos e gerar uma tabela consolidada.

### 3. 23/11 — Visualização e geração de relatórios

**Objetivo:** transformar os dados extraídos em resultados visuais e interpretáveis.

- [X] Organizar os resultados em tabelas utilizando `pandas`.
- [X] Exportar os resultados para CSV.
- [X] Criar gráficos comparativos com `Matplotlib`.
- [X] Exportar os gráficos em formato PNG.

**Entrega:** primeira versão funcional do gerador automático de relatórios.

### 4. 29/11 — Testes, documentação e publicação

**Objetivo:** finalizar o projeto e disponibilizá-lo para a comunidade.

- [X] Testar o programa com diferentes arquivos de entrada.
- [X] Corrigir erros e melhorar o tratamento de exceções.
- [X] Incluir arquivos de exemplo e resultados demonstrativos.
- [X] Documentar as limitações da ferramenta.
- [X] Revisar o repositório e publicar a versão inicial.

### 5. 06/12 — Encerramento
**Entrega:** versão inicial publicada no GitHub, com código funcional, documentação e exemplos de uso.

## 🧰 Ferramentas

- **Python:** linguagem principal.
- **pandas:** organização e exportação de tabelas.
- **Matplotlib:** geração de gráficos comparativos.
- **Módulos padrão do Python:** leitura de arquivos, manipulação de diretórios e tratamento de erros.
- **Git e GitHub:** controle de versão, colaboração e documentação.
- **Autodock Vina

