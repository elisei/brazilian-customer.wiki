# Higienizar a base

Esse comando irá identificar e remover (opcional) clientes indesejáveis originários de bots.
Exemplos de clientes afetados:
![image](https://github.com/user-attachments/assets/8c5c37f4-8b26-4d30-be80-d748455be6dc)


## Rodando

Para **apenas identificar** os clientes rode o comando:

`bin/magento o2ti:customer:sanitize_consumers`

O processo ocorrerá automaticamente e você deve aguardar o termino dele.

Após o processo será gerado o log (customer-errors.csv) dos clientes identificados com erro na pasta var/export/O2TI

Para **identificar e excluir** os clientes rode o comando:

`bin/magento o2ti:customer:sanitize_consumers --delete 1`

O processo ocorrerá automaticamente e você deve aguardar o termino dele.

Após terminar recomendamos você rodar a indexação:

`bin/magento indexer:reindex`


## Confira as alterações
Dois arquivos serão criados, na pasta var/export/O2TI, são eles:
customer-changes.csv
customer-errors.csv

O arquivo "changes" é destinada a todas as alterações realizadas com sucesso.
Já o arquivo "erros" registra todos casos de erro de validação.

# Corrigir Endereços de clientes
Bin destinada a formatar e corrigir endereços, além de e copiar valores do taxvat (quando existir) para vat_id.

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