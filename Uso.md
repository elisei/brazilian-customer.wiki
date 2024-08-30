## Rodando

Para aplicar as alterações rode o comando:

`bin/magento o2ti:customer:brazilian_format`

O processo ocorrerá automaticamente e você deve aguardar o termino dele.

Recomendamos após o final do processo fazer a indexação:

`bin/magento indexer:reindex`

## Confira as alterações
Dois arquivos serão criados, na pasta var/export/O2TI, são eles:
customer-changes.csv
customer-errors.csv

O arquivo "changes" é destinada a todas as alterações realizadas com sucesso.
Já o arquivo "erros" registra todos casos de erro de validação.