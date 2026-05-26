# Trocar Links em DOCX (Offline)

## O que faz
Aplicação local (HTML) para:
- Ler uma planilha XLSX com mapeamento de links (X -> Y, com fallback alternativo).
- Processar um ou mais arquivos DOCX.
- Trocar links automaticamente.
- Gerar um ZIP com:
  - DOCX atualizados
  - relatórios CSV
  - erros CSV
  - log TXT

## Como usar
1) Abra o arquivo `index.html` no navegador (Chrome/Edge/Brave costumam funcionar melhor).
2) Selecione a planilha XLSX (mapeamento).
3) Clique em "Analisar planilha" e confirme as colunas.
4) Selecione os DOCX.
5) Clique em "Processar DOCX e gerar ZIP".
6) Clique em "Baixar ZIP gerado".

## O que é trocado (padrão)
- Hyperlinks reais do Word (Ctrl+K), atualizando os Targets em `word/_rels/*.rels`.
- Campos do Word com `HYPERLINK "..."` dentro dos XML (documento, headers, footnotes etc).

## Opções
- Normalização: trim, http/https equivalentes, ignorar barra final.
- Modo agressivo: substitui também URLs cruas no XML (use com cuidado).

## Observações
- O processamento roda totalmente no navegador, sem enviar arquivos para servidor.
- Arquivos muito grandes podem consumir memória em dispositivos Android.


## Atualização v3
- Agora também troca o TEXTO VISÍVEL do hyperlink quando ele é uma URL (ex.: o próprio link aparece escrito). Isso é feito apenas dentro de hyperlinks para reduzir falso positivo.
