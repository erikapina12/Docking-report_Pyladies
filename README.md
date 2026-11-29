#   🐍 **RMSD Report - Projeto Pyladies 2026**

*   Comparador de RMSD entre estruturas de proteínas
*   Ferramenta Python para comparar estruturas de proteínas via RMSD.


Esta ferramenta em Python, desenvolvida para rodar no Google Colab, calcula o RMSD (Root Mean Square Deviation) entre duas ou mais estruturas de proteínas. Ela utiliza os átomos de carbono-alfa (CA) para a comparação, aceitando arquivos no formato PDB ou mmCIF, tipicamente obtidos do banco de dados RCSB PDB. A saída inclui uma tabela detalhada por resíduo em formato CSV, um resumo consolidado em CSV e gráficos comparativos em formato PNG. O usuário interage com a ferramenta através de um botão de upload para enviar os arquivos e selecionar o modo de comparação desejado.

#   **Objetivo**
Desenvolver uma ferramenta em Python capaz de ler estruturas de proteínas (PDB ou mmCIF) do banco de dados RCSB PDB, calcular o RMSD entre elas, organizar os resultados em tabelas, gerar gráficos comparativos e exportar tudo em CSV e PNG.

#   **Funcionalidades**
*   Cálculo de RMSD por carbono-alfa (CA).
*   Suporte aos formatos de arquivo PDB e mmCIF.
*   Dois modos de pareamento de resíduos: por número ou por alinhamento de sequência.
*   Geração de tabelas CSV com resultados por resíduo e resumo consolidado.
*   Criação de gráficos comparativos em PNG.
*   Execução em ambiente Google Colab com interface de upload de arquivos.

#   **Instalação e uso (Google Colab)**
A ferramenta é projetada para ser utilizada diretamente no Google Colab, sem necessidade de instalação local.

```python
# Célula 1: Instalação e Upload
!pip install biopython ipywidgets
from google.colab import files
import ipywidgets as widgets
from IPython.display import display

print("Selecione os arquivos PDB ou mmCIF para comparação:")
uploader = widgets.FileUpload(
    accept='.pdb,.cif,.mmcif',
    multiple=True
)
display(uploader)
```

```python
# Célula 2: Definição das Funções
# (Copiar o conteúdo do arquivo rmsd_proteinas_v2.py para esta célula)
# Exemplo de como as funções podem ser definidas:
import pandas as pd
from Bio.PDB import PDBParser, MMCIFParser
from Bio.Align import PairwiseAligner
import numpy as np
import matplotlib.pyplot as plt
import io

def salvar_uploads(uploader_widget):
    arquivos_dados = {}
    for nome_arquivo, info in uploader_widget.value.items():
        conteudo = io.BytesIO(info['content'])
        arquivos_dados[nome_arquivo] = conteudo
    return arquivos_dados

def executar_analise(arquivos_dados, modo='numero', cadeia_ref=None, cadeia_mod=None):
    # Implementação completa da lógica de análise
    print(f"Análise executada com modo: {modo}")
    # Retornar uma estrutura de dados com os resultados (ex: DataFrame)
    return pd.DataFrame({"Resíduo": ["10", "11"], "RMSD_Post_Sup": [0.5, 0.7]}) # Exemplo
```

```python
# Célula 3: Execução da Análise
# Exemplo de uso após o upload dos arquivos
# Supondo que 'uploader' é o widget retornado na Célula 1 e já contém arquivos

# 1. Salvar os arquivos do uploader
arquivos = salvar_uploads(uploader)

# 2. Executar a análise
# Adapte os nomes das cadeias e o modo conforme necessário
# Para comparar com o primeiro arquivo enviado:
tabela_resultados = executar_analise(arquivos, modo='sequencia', cadeia_ref=cadeia_ref, cadeia_mod=cadeia_mod)

# 3. Exibir e salvar os resultados (exemplo básico)
print("\nTabela de Resultados (Resumo):")
print(tabela_resultados)

# Salvar tabela CSV
tabela_resultados.to_csv("resumo_rmsd.csv", index=False)
print("\nResumo salvo em resumo_rmsd.csv")

# Gerar e exibir gráfico (exemplo básico)
plt.figure(figsize=(10, 6))
plt.plot(tabela_resultados['Resíduo'], tabela_resultados['RMSD_Post_Sup'], marker='o')
plt.xlabel("Resíduo")
plt.ylabel("RMSD Pós-Superposição (Å)")
plt.title("Comparação de RMSD por Resíduo")
plt.grid(True)
plt.savefig("grafico_rmsd.png")
print("\nGráfico salvo em grafico_rmsd.png")
plt.show()
```

**Parâmetros**
*   `arquivos_dados`: Dicionário contendo os arquivos PDB/mmCIF enviados.
*   `modo`: String, define o método de pareamento de resíduos. Pode ser 'numero' (padrão) ou 'sequencia'.
*   `cadeia_ref`: String, especifica a cadeia de referência a ser utilizada no modo 'sequencia' (opcional, se não especificado, tenta usar a primeira cadeia encontrada).
*   `cadeia_mod`: String, especifica a cadeia a ser comparada no modo 'sequencia' (opcional, se não especificado, tenta usar a primeira cadeia encontrada).
*   `referencia`: (Opcional) Nome do arquivo a ser usado como referência. Se não especificado, o primeiro arquivo enviado é considerado a referência.

**Saídas**
*   Tabela CSV detalhada por resíduo.
*   Tabela CSV com resumo consolidado da comparação.
*   Gráficos em PNG mostrando a distribuição do RMSD.

**Interpretação dos resultados**
O RMSD (Root Mean Square Deviation) é uma métrica que quantifica a diferença média quadrática entre as posições dos átomos (neste caso, os carbonos-alfa) de duas estruturas após uma superposição ótima.
*   Um RMSD baixo indica alta similaridade estrutural entre as duas conformações da proteína.
*   Um RMSD alto sugere diferenças estruturais significativas.
A análise por resíduo permite identificar quais partes da proteína exibem maior ou menor variação. A interpretação deve considerar o contexto biológico e o modo de comparação utilizado. O modo 'sequencia' é mais apropriado para comparar homólogos com possíveis variações na numeração ou pequenas inserções/deleções. O modo 'numero' é ideal para comparar diferentes conformações da *mesma* proteína onde a numeração dos resíduos é preservada.

**Exemplos testados**
*   Comparação de diferentes conformações da mesma proteína (ex: aberta vs. fechada).
*   Comparação de estruturas de proteínas homólogas de espécies distintas.

**Limitações**
*   A ferramenta não lê arquivos do AutoDock Vina, não realiza docking e não extrai energia de afinidade.
*   O escopo se restringe à comparação de estruturas da *mesma* proteína ou de proteínas homólogas. Não é recomendado para proteínas sem relação evolutiva.
*   A ferramenta não calcula o RMSD de ligantes.
*   A análise de sequência no modo 'sequencia' exige uma cadeia por estrutura.
*   Os avisos automáticos de pareamento são heurísticas e devem ser complementados pelo julgamento do usuário.

**Dependências**
*   Biopython
*   ipywidgets
*   pandas
*   numpy
*   matplotlib

**Autoras**
Érika Pina e Jaqueline Souza (Projeto PyLadies 2026 - Dupla: Docking Girls)

**Licença**
[LICENÇA]
