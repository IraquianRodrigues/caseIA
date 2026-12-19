Automação de tabelas de preços de fornecedores
Novo Ambiente · Case de IA e Automação de Processos
Iraquian Rodrigues

O protótipo lê um PDF de fornecedor e gera uma planilha com Produto, Variação e Preço. A equipe pode conferir os casos que exigem uma decisão comercial sem redigitar a tabela inteira.

No PDF de exemplo, o programa extraiu 104 variações de 14 produtos e registrou 8 ocorrências para conferência. A planilha foi gerada sem ajuste manual.

Resultados · Fluxograma · Execução local · Validação · Piloto proposto
Resultados
A tabela fictícia nº 27 da Oficina Modelo Móveis tem cinco páginas. A primeira informa a vigência. As demais combinam matrizes de preços, fichas de produtos, notas comerciais e uma página digitalizada.
Origem	Método de leitura	Variações
Páginas 2 e 3	Associação de linhas e colunas pela posição do texto	75
Página 4	Leitura de cada ficha separadamente e aplicação das notas comerciais	22
Página 5	Tratamento da imagem e reconhecimento óptico de caracteres (OCR)	7
Total	14 produtos e 24 códigos	104
Das 104 variações, 100 têm preço numérico. Duas trazem um traço e duas indicam “sob consulta”. O programa preserva esses marcadores para evitar que um valor ausente seja interpretado como preço zero.
Exemplo da planilha
Produto	Variação	Preço
Poltrona Cambará	CAM-01 | Única | 78 × 82 × 95 cm | Couro	R$ 7.940,00
Sofá Jatobá	JAT-02 | 3 lugares | 220 × 95 × 80 cm | Grade 2	R$ 1.389,00
Sofá Ipê	IPE-01 | Módulo de canto | 100 × 100 × 75 cm | Couro	sob consulta
Preços unitários sem IPI, conforme a vigência de 04/01/2027 indicada no documento fictício.
Quando corrigir um valor e quando pedir confirmação?
Poltrona Cambará. A página 2 indica R$ 7.490,00 para o acabamento em couro. Uma errata na página 4 corrige esse preço para R$ 7.940,00. O programa aplica a correção e preserva o valor impresso no arquivo de auditoria.

Sofá Jatobá. A Grade 2 custa R$ 1.389,00, enquanto a Grade 1 custa R$ 12.950,00. Como o fornecedor não publicou uma errata para essa opção, o programa mantém o valor original e gera um alerta. A proposta é que Compras confirme o preço antes do cadastro.

As oito ocorrências incluem esses dois casos, os quatro marcadores sem preço, uma promoção com data de término e um produto com prazo final para pedidos.
Fluxograma
```mermaid
flowchart TD
    A["PDF do fornecedor"] --> B["Ler vigência e separar páginas"]
    B --> C["Texto e fichas com pdfplumber"]
    B --> D["Imagem com Pillow e Tesseract OCR"]
    C --> E["Associar produtos, variações e preços"]
    D --> E
    E --> F["Verificar duplicidades, erratas e vigência"]
    F --> G["Gerar CSV, auditoria e Excel"]
    G --> H{"Há preço duvidoso?"}
    H -->|Sim| I["Compras consulta o fornecedor"]
    H -->|Não| J["Cadastro confere uma amostra"]
    I --> K["Cadastro aprova apenas valores confirmados"]
    J --> K
    classDef humano fill:#F9E8DE,stroke:#A1431F,color:#67280F
    classDef entrega fill:#DDEEE8,stroke:#135B4E,color:#153F39
    class H,I,J,K humano
    class G entrega
```
A automação termina na geração dos arquivos. O trecho em laranja representa a revisão humana proposta. O protótipo não altera o cadastro de produtos.
Execução local
O caminho recomendado usa Python 3.12 e Tesseract OCR com o idioma eng. A execução de referência usou Tesseract 5.5.0. Instale o Tesseract separadamente e deixe o executável disponível no PATH.

O PDF de exemplo é fornecido separadamente. Para reproduzir o teste, salve uma cópia da tabela nº 27 como exemplo.pdf na raiz do projeto. Execute os comandos a partir dessa pasta.
Windows · PowerShell
tesseract --version
tesseract --list-langs
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe extrair.py exemplo.pdf
.\.venv\Scripts\python.exe excel.py
.\.venv\Scripts\python.exe verificar.py
<details>
<summary>Linux e macOS</summary>tesseract --version
tesseract --list-langs
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python extrair.py exemplo.pdf
.venv/bin/python excel.py
.venv/bin/python verificar.py
</details>Arquivos gerados
Arquivo	Conteúdo
saida/Tabela_Precos.xlsx	Abas Preços e Conferência com filtros e observações por código
saida/Tabela_Precos.csv	Produto, variação e preço em UTF-8 com BOM, separados por ponto e vírgula
saida/auditoria.json	Página de origem, leituras brutas do OCR, valores em centavos e histórico das correções
Para gerar apenas o CSV e a auditoria, execute [extrair.py](./extrair.py). O [excel.py](./excel.py) lê a auditoria e cria a planilha com openpyxl. As versões das dependências estão em [requirements.txt](./requirements.txt).

O exportador original [excel.mjs](./excel.mjs) usa Node.js e o pacote @oai/artifact-tool, disponível no ambiente de desenvolvimento. A versão em Python reproduz os dados das duas abas sem precisar desse pacote. A formatação visual pode variar.
Validação
O [verificar.py](./verificar.py) é independente da extração. Ele verifica a cobertura por página, a unicidade de cada combinação de código e opção, a sequência de preços e marcadores e a consistência entre os arquivos gerados.

Saída esperada para a tabela nº 27 após executar os três scripts em Python:
104 variações exportadas em saida
CSV e auditoria OK. 14 produtos, 24 códigos, 100 preços e 4 marcadores.
Excel OK. 104 variações e 8 ocorrências conferidas.
Se a leitura da página digitalizada divergir, confira se eng aparece em tesseract --list-langs e compare a versão do Tesseract com a de referência. Antes de usar a planilha, confirme que a execução atual terminou sem erros.
Piloto proposto
O protótipo foi testado em um único PDF. Os recortes da página digitalizada, a ordem das páginas e as regras comerciais dependem desse formato. O processamento é local e dispensa chaves de API.

Para avaliar outros fornecedores, proponho um piloto com 10 PDFs de pelo menos 3 fornecedores. A equipe processaria os mesmos documentos manualmente e com automação, medindo o tempo de trabalho por tabela, as divergências por campo e os casos que exigem revisão.

Em formatos desconhecidos, a IA generativa poderia sugerir quais colunas correspondem a produto, variação e preço. Cadastro validaria esse mapeamento no PDF antes de usá-lo. Essa etapa ainda não faz parte do código.

Estimativa de ganho. Se a equipe receber 20 tabelas por mês e o trabalho por tabela cair de 45 para 15 minutos, incluindo a conferência, o ganho será de 10 horas mensais. Esse cenário é uma hipótese para o piloto. A decisão de ampliar o uso depende de reduzir o tempo sem aumentar a taxa de erros.
